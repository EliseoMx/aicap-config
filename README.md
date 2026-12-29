# aicap-config

Configuración que la app **aiCap** revisa cada vez que tiene internet: quién puede entrar, a qué
servidores se puede conectar y cuál es la versión más nueva.

> Este repositorio es **público**: cualquiera puede leerlo, pero **solo el dueño puede editarlo**.
> Nunca pongas aquí contraseñas, tokens ni datos de solicitantes. La única excepción es la clave de
> [`pruebas`](#pruebas), que solo abre ejemplos inventados.

## Un archivo para cada app

| Archivo | App |
|---|---|
| [`config.json`](config.json) | **aiCap DEV** (franja naranja) |
| [`config-prod.json`](config-prod.json) | **aiCap** (productiva) |

Son independientes: bloquear a alguien en uno no lo bloquea en el otro.

## Cómo hacer un cambio

1. Abre el archivo de la app que quieres cambiar y toca el lápiz ✏️ (Edit).
2. Haz el cambio.
3. **Sube `version` en 1** (por ejemplo de `3` a `4`) y cambia `actualizado` a la fecha de hoy.
4. Toca **Commit changes**.
5. Revisa la pestaña **Actions**: si sale ✅ el archivo está bien; si sale ❌, algo quedó mal escrito
   (la app lo ignora y sigue usando la última configuración buena).

Las apps lo toman en unos minutos: al abrirse, al volver a ellas, al recuperar internet y antes de
iniciar sesión.

## Qué significa cada parte

### `conexiones`

Qué direcciones de servidor acepta la app.

| Valor | Qué hace |
|---|---|
| `"ambos"` | Acepta `https://` y `http://`. Con `http`, la app avisa que la conexión no es segura. |
| `"solo_https"` | Solo acepta `https://`. Los servidores `http` ya guardados se ven en gris y no se pueden usar; si alguien tenía la sesión abierta en uno, se le cierra (lo capturado se queda en su celular). |

```json
"conexiones": "solo_https"
```

- Si el campo falta, vale `"ambos"`.
- Con `http` la contraseña y los datos de los solicitantes viajan **sin cifrar**: úsalo solo si ese
  servidor no tiene `https`.
- Funciona a partir de la versión siguiente a la **0.4.2**. La 0.4.2 y las anteriores solo aceptan `https`.

### `puertos` (opcional)

Si alguien agrega un servidor **sin escribir el puerto** y no contesta en el normal, la app lo busca en estos.

```json
"puertos": [8080, 8443, 9090]
```

- Si el campo falta, busca en 8080, 8443, 8081, 8000 y 5000. Con `[]` no busca en ninguno.
- Máximo 10 puertos. Si la persona escribió el puerto, solo se usa ese.
- Funciona desde la versión **0.6.0**.

### `acceso`

| Campo | Qué hace |
|---|---|
| `modo` | `"lista"`: solo entran los de `usuariosPermitidos`. `"todos"`: entra cualquiera menos los bloqueados. |
| `usuariosPermitidos` | Usuarios que pueden entrar (como los escriben en la app). |
| `usuariosBloqueados` | Usuarios que **nunca** pueden entrar, en ningún servidor. Si alguien está en las dos listas, gana bloqueados. |
| `porServidor` | Reglas para un servidor en particular (abajo). |
| `mensajeNoPermitido` | Lo que ve quien no puede entrar (la app muestra además su usuario). |

No importan mayúsculas ni espacios: `Juan.Perez` y `juan.perez` son el mismo. Si un usuario ya tenía
la sesión abierta y lo bloqueas o lo quitas, la app le cierra la sesión la próxima vez que revise
(lo que tenía capturado se queda guardado en su celular).

#### Permitir o bloquear por servidor

El mismo usuario puede existir en varios servidores. En `porServidor` hay un bloque por servidor, con
sus propios usuarios:

```json
"porServidor": [
  {
    "servidor": "https://caja-uno.mx",
    "modo": "todos",
    "usuariosPermitidos": [],
    "usuariosBloqueados": ["juan"]
  },
  {
    "servidor": "https://caja-dos.mx",
    "modo": "lista",
    "usuariosPermitidos": ["juan", "maria"],
    "usuariosBloqueados": []
  }
]
```

Aquí `juan` no entra a caja-uno, pero sí a caja-dos; y a caja-dos solo entran `juan` y `maria`.

- Un servidor con bloque propio usa **sus** reglas; los demás usan las generales.
- El `usuariosBloqueados` general gana siempre.
- `servidor` es la dirección (da igual si termina en `/AicapAPI` o si es `http` o `https`) o `"dev"` para Desarrollo.
- Ojo: las direcciones que escribas aquí quedan **a la vista**, porque este repositorio es público.

### `pruebas`

Usuario y contraseña que abren la app en **modo de prueba**: ejemplos inventados, sin servidor y sin
que nada salga del celular. Funciona desde la versión 0.8.0.

```json
"pruebas": { "activo": true, "usuario": "demo", "clave": "la-que-quieras" }
```

| Campo | Qué hace |
|---|---|
| `activo` | `true` = encendido. `false` = apagado, y a quien estuviera dentro se le cierra la sesión. |
| `usuario` | Con qué usuario se entra. No importan mayúsculas ni espacios al principio o al final. |
| `clave` | La contraseña, tal cual (aquí sí importan mayúsculas). |

- La clave queda **a la vista** de cualquiera: no uses una que tengas en otro lado.
- Elige un usuario que no exista en tus servidores, para no confundirlo con uno real.
- La primera vez el celular necesita internet, para leer este archivo. Después también abre sin internet.
- No pasa por `acceso` (listas y bloqueos) ni se anota en `registroAccesos`.

### `registroAccesos`

Dirección del servicio que anota quién entra y en qué servidor. Vacío (`""`) = apagado. Los registros
se guardan aparte, en el repositorio **privado** `aicap-accesos`.

### `ambientes`

Solo en `config.json` (DEV). La app productiva no trae servidores: cada quien agrega el suyo.

Servidores que aparecen en la app, en el orden en que los escribas.

| Campo | Qué hace |
|---|---|
| `id` | Identificador. `"dev"` es Desarrollo (su dirección ya viene dentro de la app). |
| `nombre` | Cómo se ve en la app. |
| `url` | Dirección de la API. **Opcional** para `"dev"`; obligatoria para cualquier otro. |
| `predeterminado` | `true` en el que se usa si el asesor no elige otro (solo uno). |

Ejemplo con un segundo servidor (fíjate en la coma entre los dos renglones):

```json
"ambientes": [
  { "id": "dev", "nombre": "Desarrollo", "predeterminado": true },
  { "id": "prod", "nombre": "Producción", "url": "https://servidor-de-fmc.mx/AicapAPI" }
]
```

La `url` puede terminar en `/AicapAPI` o solo con el dominio (`https://servidor.mx/`): la app agrega
`/AicapAPI/` si hace falta. Un renglón sin `url` válida se ignora, y uno con
`http://` también si `conexiones` es `"solo_https"`.

Para quitar un servidor, borra su renglón: quien lo estuviera usando pasa al predeterminado.

### `app`

| Campo | Qué hace |
|---|---|
| `versionMinima` | Quien tenga una versión **menor** no puede usar la app hasta actualizar. |
| `versionActual` | Quien tenga una versión menor ve el aviso "Hay una versión nueva" (puede posponerlo). |
| `urlDescarga` | Liga directa al APK (un Release de `aicap-descargas`). |
| `notasVersion` | Qué trae la versión nueva (opcional). Es lo único que ven quienes tienen la 0.4.1 o una anterior. |
| `historial` | Qué trajo cada versión (abajo). |
| `mensajeActualizar` | Texto del aviso. |

#### `historial`

Si alguien se salta versiones, la app le muestra lo que trajo **cada una** de las que le faltan. Al
publicar una versión, agrega su renglón **arriba** y no borres los anteriores:

```json
"historial": [
  { "version": "0.4.1", "notas": "Patrimonio opcional según el crédito." },
  { "version": "0.3.11", "notas": "Entrar cuando el servidor no responde." }
]
```

## Reglas para no romper el archivo

- Textos entre comillas dobles: `"eliseo"`.
- Coma entre elementos, **pero no después del último**.
- Si dudas, pega el contenido en <https://jsonlint.com> antes de guardar.
