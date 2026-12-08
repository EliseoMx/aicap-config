# aicap-config

Configuración que la app **aiCap** revisa cada vez que tiene internet: quién puede entrar, a qué
servidores se puede conectar y cuál es la versión más nueva.

> Este repositorio es **público**: cualquiera puede leerlo, pero **solo el dueño puede editarlo**.
> Nunca pongas aquí contraseñas, tokens ni datos de solicitantes.

## Cómo hacer un cambio

1. Abre [`config.json`](config.json) y toca el lápiz ✏️ (Edit).
2. Haz el cambio.
3. **Sube `version` en 1** (por ejemplo de `3` a `4`) y cambia `actualizado` a la fecha de hoy.
4. Toca **Commit changes**.
5. Revisa la pestaña **Actions**: si sale ✅ el archivo está bien; si sale ❌, algo quedó mal escrito
   (la app lo ignora y sigue usando la última configuración buena).

Las apps lo toman en unos minutos: al abrirse, al volver a ellas, al recuperar internet y antes de
iniciar sesión.

## Qué significa cada parte

### `acceso`

| Campo | Qué hace |
|---|---|
| `modo` | `"lista"`: solo entran los de `usuariosPermitidos`. `"todos"`: entra cualquiera menos los bloqueados. |
| `usuariosPermitidos` | Usuarios que pueden entrar (como los escriben en la app). |
| `usuariosBloqueados` | Usuarios que **nunca** pueden entrar. Si alguien está en las dos listas, gana bloqueados. |
| `mensajeNoPermitido` | Lo que ve quien no puede entrar (la app muestra además su usuario). |

No importan mayúsculas ni espacios: `Juan.Perez` y `juan.perez` son el mismo. Si un usuario ya tenía
la sesión abierta y lo bloqueas o lo quitas, la app le cierra la sesión la próxima vez que revise
(lo que tenía capturado se queda guardado en su celular).

### `ambientes`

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
`/AicapAPI/` si hace falta. Un renglón sin `url` válida (que no empiece con `https://`) se ignora.

Para quitar un servidor, borra su renglón: quien lo estuviera usando pasa al predeterminado.

### `app`

| Campo | Qué hace |
|---|---|
| `versionMinima` | Quien tenga una versión **menor** no puede usar la app hasta actualizar. |
| `versionActual` | Quien tenga una versión menor ve el aviso "Hay una versión nueva" (puede posponerlo). |
| `urlDescarga` | Liga directa al APK (un Release de `aicap-descargas`). |
| `notasVersion` | Qué trae la versión nueva (opcional). |
| `mensajeActualizar` | Texto del aviso. |

## Reglas para no romper el archivo

- Textos entre comillas dobles: `"eliseo"`.
- Coma entre elementos, **pero no después del último**.
- Si dudas, pega el contenido en <https://jsonlint.com> antes de guardar.
