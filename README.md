# Calendario

Aplicación web de un solo archivo (`index.html`) creada para el curso de Tecnologías Web. Muestra un calendario mensual de Chile con feriados por año, santoral diario e información del clima.

> El repositorio conserva el nombre histórico `CalendarioJQuery`, pero la versión actual está implementada en HTML, CSS y JavaScript vanilla sin dependencias de scripts externos.

## Uso
Todo vive en [index.html](index.html). Basta con abrirlo en el navegador (requiere conexión a internet para consultar las APIs).

## Qué incluye
- **Calendario propio accesible** (grilla de 6 semanas fijas iniciando en lunes, patrón ARIA `grid`):
  - Navegación por botones (`‹`, `›`, **Hoy**), selectores de mes/año y teclado completo.
  - Feriados marcados con color, ícono de bandera y etiqueta visible en escritorio; fines de semana diferenciados.
  - Fecha seleccionada sincronizada en la URL (`#YYYY-MM-DD`) para compartir un día específico.
- **Día seleccionado:** fecha larga, tipo de día (Feriado con detalle, Fin de semana o Día hábil) y santoral.
- **Próximos feriados:** los 5 siguientes feriados desde hoy (cruzando al año siguiente si hace falta), clicables para saltar al día en el calendario.
- **Clima:** resumen en la cabecera y tarjeta con temperatura, condición, humedad, ciudad, hora del reporte y estación.
- **Tema claro y oscuro:** sigue la preferencia del sistema por defecto e incluye un botón (sol/luna) para alternarlo manualmente.
- **Diseño responsivo y accesibilidad WCAG 2.2 AA:** adaptable desde 320 px hasta escritorio, soporte de `prefers-reduced-motion` y `forced-colors`.

## Atajos de teclado en el calendario
| Tecla | Acción |
|---|---|
| `←` `→` `↑` `↓` | Moverse por día o semana |
| `Inicio` / `Fin` | Ir al lunes / domingo de la semana |
| `RePág` / `AvPág` | Mes anterior / siguiente |
| `Mayús + RePág` / `AvPág` | Año anterior / siguiente |
| `Enter` o `Espacio` | Seleccionar el día enfocado |

## APIs usadas (`https://api.boostr.cl`)
| Endpoint | Uso |
|---|---|
| `/holidays/{año}.json` | Feriados por año. Se carga el año actual al inicio y los demás al navegar. Los años sin datos informan que no hay información disponible |
| `/santorales.json` | Santoral por mes y día (febrero no incluye el 29) |
| `/weather/{estación}.json` | Clima actual (por defecto `SCIC`, Curicó) |

> La API aplica *rate limit* (HTTP 429). Las respuestas se almacenan en `localStorage` (feriados y santoral 24 h, clima 15 min), se reintenta una vez ante fallos transitorios y, si la red falla, se utilizan los datos guardados aunque estén vencidos. Cada bloque permite reintentar manualmente en caso de error.

## Configuración
Al inicio del `<script>` de `index.html` está el objeto `CONFIG` (URL base de la API, estación del clima, tiempos de caché, cantidad de próximos feriados y rango de años del selector).
