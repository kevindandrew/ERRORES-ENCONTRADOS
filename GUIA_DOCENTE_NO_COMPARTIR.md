# Guia del docente - NO compartir con los estudiantes

Lista de los 25 errores intencionales metidos en el codigo. Borra este
archivo (o no lo incluyas) antes de publicar el repo para los estudiantes.

Este proyecto es mas dificil que los anteriores a proposito: la mayoria de
los bugs son de LOGICA (condiciones invertidas, comparadores al reves,
`||` vs `??`, `reduce` sin valor inicial, un DELETE sin WHERE, etc), no
simples nombres mal escritos. Los bugs #21-25 son de otro nivel: no basta
con leer el codigo con calma, hay que conocer (o ir a investigar) un
concepto concreto - inyeccion SQL, coercion de tipos en Zod, pooling de
conexiones en node-postgres, codigos de error de Postgres, o como se
parsean fechas DATE. Etiquetas:

- **[Editor]** - TypeScript lo marca en rojo.
- **[Terminal]** - solo se ve corriendo `npm run dev` y probando el
  endpoint (error de Postgres, crash, etc).
- **[Logica]** - no truena nada, el comportamiento simplemente esta mal;
  hay que pensar en casos borde para notarlo.
- **[Investigar]** - para encontrarlo o arreglarlo bien hace falta conocer
  (o consultar documentacion sobre) un concepto especifico, no solo leer el
  codigo.

## Global y middlewares

1. **`src/config/db.ts`** [Terminal] - `process.env.DB_PASWORD` esta mal
   escrito (falta una S), asi que siempre es `undefined`. Se nota al
   pegarle a cualquier endpoint que toque la base de datos.
   Fix: `process.env.DB_PASSWORD`.

2. **`src/index.ts`** [Logica] - `app.use(errorHandler)` esta montado
   ANTES de las rutas de los recursos. Express solo usa un middleware de
   errores para capturar errores de lo que viene DESPUES de el en la
   cadena, asi que los errores lanzados por cualquier controller nunca
   llegan a `errorHandler`: en vez de la respuesta JSON `{ error: ... }`
   que documenta Swagger, el cliente recibe la pagina de error por
   defecto de Express (HTML con el stack trace). No truena el arranque,
   solo se nota al forzar un error real (por ejemplo, con el bug #4).
   Fix: mover `app.use(errorHandler)` hasta el final, despues de montar
   los 4 routers.

3. **`src/middlewares/validate.ts`** [Terminal / Logica] - al fallar la
   validacion, responde con `res.status(400)` pero le falta el `return`.
   El codigo sigue corriendo y llega a `req.body = resultado.data`. Ojo:
   TypeScript NO marca esto en rojo (Zod v4 tipa `data` como opcional en
   ambas ramas del resultado a proposito, para que no truene el build), asi
   que este es un bug puramente de runtime. En la practica, `resultado.data`
   es `undefined` cuando la validacion fallo, entonces `req.body` queda
   `undefined` y la request sigue hacia el controller con un body vacio; si
   el controller llega a intentar responder de nuevo (por ejemplo al
   guardar `undefined` en la base de datos y fallar), revienta con
   `ERR_HTTP_HEADERS_SENT: Cannot set headers after they are sent to the
client` en la terminal, porque ya se habia mandado la respuesta 400.
   Fix: agregar `return;` justo despues del `res.status(400).json(...)`.

## Cursos

4. **`src/models/cursos.model.ts`** (`eliminarCurso`) [Logica, grave] -
   al `DELETE` le falta `WHERE id = $1`. La query queda como
   `DELETE FROM cursos` a secas, asi que **borra todos los cursos**, no
   solo el que se pidio. El `id` incluso se sigue pasando como parametro,
   pero como no se usa en el texto de la query, Postgres lo ignora sin
   quejarse. Si un grupo lo dispara sin querer, solo tienen que volver a
   correr `sql/schema.sql`.
   Fix: `"DELETE FROM cursos WHERE id = $1"`.

5. **`src/controllers/cursos.controller.ts`** (`GET /:id`) [Logica] - la
   condicion esta invertida: `if (curso) { 404 }`. Si el curso SI existe,
   responde 404; si NO existe, cae al `res.json(curso)` con `curso`
   siendo `undefined`.
   Fix: `if (!curso) { ... }`.

6. **`src/models/cursos.model.ts`** (`actualizarCurso`) [Logica] - el
   arreglo de valores manda `descripcion` y `nombre` invertidos respecto
   a los placeholders `$1`/`$2`.
   Fix: mandar `[nombre, descripcion, id]` en ese orden.

7. **`src/models/cursos.model.ts`** (`obtenerCursos`) [Terminal] -
   `FROM curso` (le falta la S). Postgres responde
   `relation "curso" does not exist`.
   Fix: `FROM cursos`.

## Estudiantes

8. **`src/models/estudiantes.model.ts`** (`obtenerEstudiantes`) [Logica] -
   el comparador del `.sort()` esta al reves (`b.edad - a.edad`), asi que
   la lista sale ordenada de mayor a menor edad en vez de menor a mayor.
   No truena nada, solo el orden esta mal.
   Fix: `(a, b) => a.edad - b.edad`.

9. **`src/schemas/estudiantes.schema.ts`** [Logica] - `edad` permite hasta
   180 (`.max(180)`), un cero de mas; deberia ser 18.
   Fix: `.max(18)`.

10. **`src/controllers/estudiantes.controller.ts`** (`PUT /:id`) [Logica]
    - en vez de usar `req.params.id`, usa `Number(req.body.curso_id)`
      para el id a actualizar. Es un copy-paste de otra linea parecida.
      Termina actualizando (o intentando actualizar) el registro
      equivocado.
      Fix: `const id = Number(req.params.id);`.

11. **`src/models/estudiantes.model.ts`** (`obtenerEstudiantePorId`)
    [Terminal] - `WHERE di = $1` (las letras de "id" estan invertidas).
    Postgres responde `column "di" does not exist`. Esto tambien afecta
    a `actualizarEstudiante`, que llama a esta funcion primero.
    Fix: `WHERE id = $1`.

## Profesores

12. **`src/controllers/profesores.controller.ts`** (`DELETE /:id`)
    [Logica] - no revisa el resultado de `eliminarProfesor`, siempre
    responde 200 aunque el profesor no exista.
    Fix: usar el booleano que devuelve `eliminarProfesor` y responder 404
    si es `false`.

13. **`src/schemas/profesores.schema.ts`** [Logica] - el regex de email
    (`/^\S+@\S+$/`) parece validar un correo pero es demasiado permisivo:
    acepta cosas como `"a@b"` sin dominio real. Hay que revisar el regex
    con calma, no basta con ver que "hay una validacion".
    Fix: usar `.email()` de zod en vez de un regex casero.

14. **`src/models/profesores.model.ts`** (`crearProfesor`) //GRUPO 4
    [Prueba/Logica] - el INSERT solo incluye `nombre` y `email`; aunque
    el profesor mande `telefono`, nunca se guarda (siempre queda `null`).
    Fix: agregar `telefono` a las columnas y a los placeholders del
    INSERT.

15. **`src/controllers/profesores.controller.ts`** (`POST /`) //GRUPO 4
    [Editor + Terminal] - llama a `crearProfesores` (con "s" de mas) en
    vez de la funcion importada `crearProfesor`.
    Fix: `crearProfesor(req.body)`.

## Calificaciones

16. **`src/models/calificaciones.model.ts`** (`crearCalificacion`)
    [Logica] - `estudiante_id` y `profesor_id` estan invertidos en el
    arreglo de valores respecto a los placeholders, asi que la
    calificacion queda asociada al profesor y estudiante equivocados
    (ambos son numeros validos, asi que no truena nada).
    Fix: mandar `[data.estudiante_id, data.profesor_id, data.materia, data.nota]`.

17. **`src/models/calificaciones.model.ts`** (`actualizarCalificacion`)
    [Logica, el bug estrella] - `const nota = data.nota || actual.nota;`.
    Como `0` es un valor "falsy" en JavaScript, si alguien manda
    `{ "nota": 0 }` para reprobar a un estudiante, `0 || actual.nota`
    devuelve `actual.nota` (la nota vieja) en vez de `0`. La nota nunca
    se puede bajar a 0 con un PUT.
    Fix: `const nota = data.nota ?? actual.nota;` (usar `??`, que solo
    cae al valor por defecto si es `null`/`undefined`, no si es `0`).

18. **`src/schemas/calificaciones.schema.ts`** [Logica] - `nota` permite
    hasta 99 (`.max(99)`), asi que nunca se puede registrar una nota
    perfecta de 100.
    Fix: `.max(100)`.

19. **`src/controllers/calificaciones.controller.ts`** [Logica] - la ruta
    `/:id` esta declarada antes que `/estudiante/:estudianteId`, entonces
    Express hace match con `/:id` primero y
    `GET /api/calificaciones/estudiante/5` nunca llega a la ruta
    correcta.
    Fix: mover `/estudiante/:estudianteId` antes que `/:id`.

20. **`src/controllers/calificaciones.controller.ts`** (`GET
/estudiante/:estudianteId`) [Logica, el otro bug estrella] -
    `calificaciones.reduce((acc, c) => acc + c.nota)` sin valor inicial.
    Tres casos distintos, todos rotos:
    - 0 calificaciones: `reduce` sobre un arreglo vacio sin valor inicial
      lanza `TypeError: Reduce of empty array with no initial value`
      (se ve clarito en la terminal).
    - 1 calificacion: `reduce` nunca ejecuta el callback y devuelve el
      objeto `Calificacion` completo como si fuera la suma; al dividirlo
      entre 1 da `NaN`.
    - 2+ calificaciones: la primera iteracion hace
      `calificacionObjeto + numero`, que en JS concatena como string
      (`"[object Object]85"`) en vez de sumar. El promedio sale un
      churro de texto, no un numero.
      Ademas, como TypeScript infiere que el acumulador debe ser del mismo
      tipo que los elementos del arreglo (`Calificacion`), esto tambien
      puede marcar error en el editor al compilar (`npm run build`),
      aunque en modo dev con `tsx` corre igual.
      Fix: `calificaciones.reduce((acc, c) => acc + c.nota, 0)`, agregando
      el `0` como valor inicial. Con eso los tres casos quedan bien (una
      lista vacia da promedio 0/NaN controlado si se decide manejarlo,
      pero al menos ya no truena ni concatena texto).

## Nivel avanzado (hay que investigar, no solo leer)

21. **`src/models/estudiantes.model.ts`** (`buscarEstudiantesPorNombre`),
    endpoint **`GET /api/estudiantes/buscar?nombre=...`**
    [Investigar, grave] - el `nombre` que manda el cliente se concatena
    directo en el texto del SQL (`ILIKE '%${nombre}%'`) en vez de ir como
    parametro. Es una inyeccion SQL clasica: un `nombre` como
    `' OR '1'='1` devuelve TODOS los estudiantes, y con mas esfuerzo se
    podria leer o borrar datos de otras tablas. Hay que investigar que es
    una inyeccion SQL y como pg soporta parametros (`$1`, `$2`, ...) en
    `pool.query(texto, valores)`.
    Fix: `pool.query("SELECT * FROM estudiantes WHERE nombre ILIKE $1 ORDER BY id", ["%" + nombre + "%"])`.

22. **`src/schemas/calificaciones.schema.ts`** (`filtroCalificacionesSchema`),
    endpoint **`GET /api/calificaciones?notaMinima=80`**
    [Investigar] - Express siempre entrega los query params como strings
    (`?notaMinima=80` llega como `"80"`), pero el schema usa
    `z.number()`, que rechaza cualquier string aunque parezca numero. El
    filtro falla siempre con 400 "Expected number, received string". Hay
    que investigar la coercion de tipos en Zod.
    Fix: usar `z.coerce.number()` en vez de `z.number()` para `notaMinima`.

23. **`src/models/calificaciones.model.ts`**
    (`validarEstudianteYProfesorExisten`, se llama desde el `POST /`)
    [Investigar, grave] - se pide un cliente dedicado con `pool.connect()`
    para hacer dos consultas relacionadas, pero nunca se llama a
    `client.release()`. Cada `POST /api/calificaciones` deja una conexion
    "atrapada" fuera del pool (el pool por defecto de `pg` tiene 10). Tras
    ~10 requests el pool se agota y las siguientes llamadas a cualquier
    endpoint se quedan colgadas esperando una conexion libre. Hay que
    investigar la diferencia entre `pool.query()` y `pool.connect()` en
    node-postgres, y por que hace falta un `try/finally` con
    `client.release()`.
    Fix: envolver las consultas en `try { ... } finally { client.release(); }`.

24. **`sql/schema.sql`** (FK `calificaciones.profesor_id`) +
    **`src/controllers/profesores.controller.ts`** (`DELETE /:id`)
    [Investigar] - la FK hacia `profesores` ya NO tiene
    `ON DELETE CASCADE` a proposito (regla de negocio: no perder el
    historial de notas). Si se borra un profesor con calificaciones,
    Postgres rechaza el DELETE con el error `foreign_key_violation`
    (codigo `23503`), pero el controller manda ese error tal cual a
    `next(err)` -> `errorHandler`, asi que el cliente recibe un 500
    generico con el mensaje crudo de Postgres en vez de un 409 claro. Hay
    que investigar los codigos de error de PostgreSQL (appendix "Error
    Codes" de la documentacion oficial) y como node-postgres los expone en
    `err.code`.
    Fix: en el catch, revisar `if (err.code === "23503") { res.status(409).json({ error: "No se puede borrar: el profesor tiene calificaciones registradas" }); return; }` antes de pasar a `next(err)`.

25. **`src/models/calificaciones.model.ts`** (`obtenerCalificacionesDeHoy`),
    endpoint **`GET /api/calificaciones/hoy`**
    [Investigar, sutil] - node-postgres devuelve las columnas `DATE` como
    objetos `Date` en medianoche UTC. El filtro compara con
    `getFullYear()/getMonth()/getDate()`, que usan la zona horaria LOCAL
    del servidor (no UTC). Si el servidor corre en una zona horaria
    negativa (toda America Latina, por ejemplo Costa Rica en UTC-6), la
    fecha se corre un dia hacia atras SIEMPRE, y el endpoint puede devolver
    una lista vacia aunque si haya calificaciones de hoy. Hay que
    investigar como node-postgres parsea columnas `DATE` y la diferencia
    entre los metodos UTC (`getUTCDate`) y locales (`getDate`) de `Date` en
    JavaScript. Para reproducirlo en una maquina con zona horaria UTC o
    positiva, hay que forzar `TZ=America/Costa_Rica npm run dev` (o la que
    corresponda) antes de probar.
    Fix: comparar usando los metodos UTC (`getUTCFullYear`, etc.) ya que
    Postgres entrega la fecha en UTC, o formatear ambos lados como
    `"YYYY-MM-DD"` con `toISOString().slice(0, 10)`.

## Resumen rapido

- Terminal (SQL o env var mal escritos, o solo se ve en runtime): #1, #3,
  #7, #11 (4 bugs)
- Editor + Terminal (typos de nombre / tipos): #15, y parcialmente #20
  (1-2 bugs)
- Logica pura (hay que pensar, no solo mirar el editor): #2, #4, #5, #6,
  #8, #9, #10, #12, #13, #14, #16, #17, #18, #19, #20 (la gran mayoria)
- Investigar / documentacion (nivel avanzado): #21 (inyeccion SQL), #22
  (coercion de Zod), #23 (fuga de conexiones del pool), #24 (codigos de
  error de Postgres), #25 (Date/UTC vs local) (5 bugs)

Bug mas peligroso: #4 (DELETE sin WHERE) empatado con #21 (inyeccion SQL).
Bugs mas "jugosos" para discutir en grupo: #17 (`||` vs `??`), #20
(`reduce` sin valor inicial), #23 (fuga de conexiones) y #25 (UTC vs
local).
