Calendario para el curso de Tecnologías Web.

**Creado con:**
- JQuery 3.7.1
- JQueryUI 1.14.1 (datepicker), cargados desde `code.jquery.com` con SRI
- API's de https://api.boostr.cl

## Uso
Todo vive en un único archivo, `index.html`. Basta con abrirlo en el navegador (requiere conexión a internet).

## Qué muestra
- Calendario con los feriados marcados.
- Información de hoy (fecha y santoral).
- Información del día seleccionado (feriado y santoral).
- Clima actual de la estación configurada.
- Listado de feriados de los años consultados.

## APIs usadas
| Endpoint | Uso |
|---|---|
| `/holidays/{año}.json` | Feriados de un año. Se carga el año actual al inicio y los demás al navegar por el calendario. Los años sin datos devuelven una lista vacía y se informa "Sin información de feriados para este año" |
| `/santorales.json` | Santoral por mes y día (febrero no tiene 29) |
| `/weather/{estación}.json` | Clima actual (por defecto `SCIC`, Curicó) |

> La API aplica *rate limit* (HTTP 429). Por eso las respuestas se guardan en `localStorage` (feriados y santoral 24 h, clima 15 min), se reintenta una vez y, si la red falla, se usan los datos guardados aunque estén vencidos.

## Configuración
Al inicio del `<script>` de `index.html` está el objeto `CONFIG` (URL base, estación del clima, tiempos de caché y espera de reintento).

## Estructura del código
- `estado`: único objeto con los feriados (`Map` por fecha ISO), el santoral y la fecha seleccionada.
- `pedirDatos` / `cargarConCache`: acceso a la API con validación, reintento y caché.
- `cargarFeriadosAnio`, `cargarSantoral`, `cargarClima`: cada fuente se carga y falla de forma independiente.
- Los datos de la API se insertan como texto (nunca como HTML).
