# Pandora · demos guiadas

Prototipos de un salón de belleza «AI-first». Son demos guiadas: responden solo los botones y
mensajes sugeridos, no se envía nada a ningún servidor y todos los nombres, precios y datos
son ficticios.

El repositorio es **privado** y GitHub Pages está apagado, así que las demos se abren desde el
disco: descarga la carpeta y abre `index.html` en el navegador. Desde ahí se llega a las seis.

| | Demo | De qué va |
|---|---|---|
| 1 | [`recepcion/`](recepcion/) | **Un día en Pandora** — una clienta escribe de noche; la recepcionista agenda, cobra el anticipo, pasa a la especialista lo que es de salud, factura y responde la reseña. Seis pasos, con las respuestas en texto o nota de voz. |
| 2 | [`contenido/`](contenido/) | **Contenido sin estrés** — investigación → tres ideas → tres diseños → aprobación en Slack → publicación → resultados a las 48 h y a las 2 semanas. |
| 3 | [`datos/`](datos/) | **Los números del lunes** — preguntas en lenguaje normal y respuestas con tablas y gráficas; resumen semanal y telemetría de los equipos Venus. |
| 4 | [`autocuidado/`](autocuidado/) | **Tu plan de autocuidado** — conversación en vez de formulario, plan revisado por la especialista, acompañamiento de cuatro semanas y resumen del mes con la membresía. |
| 5 | [`ficha/`](ficha/) | **La ficha que se arma sola** — la ficha de una clienta armada desde siete fuentes, con «rayos X» para ver de dónde salió cada dato y tres propuestas de qué hacer hoy. |
| 6 | [`mapa/`](mapa/) | **El mapa de tus clientas** — de qué colonias llegan, cuánto gastan, cada cuánto vuelven y por dónde te encontraron; al final, dónde convendría abrir el segundo salón. |

Páginas HTML de un solo archivo, sin dependencias salvo las fuentes de Google Fonts.

**Créditos de los materiales.** Las fotos de seguimiento de la demo 5 y las imágenes de la demo 2
son de archivo (Unsplash), no de clientas reales. La geometría del mapa de la demo 6 —límites de
las alcaldías, avenidas, áreas verdes, agua y aeropuerto— viene de © colaboradores de
OpenStreetMap, simplificada e incrustada en la página; el Bosque de Chapultepec está trazado de
forma aproximada porque no figura como área en OSM.

Para volver a publicarlas en la web: `gh repo edit SergeyShk/pandora-demo --visibility public` y
reactivar Pages desde la rama `main`, carpeta raíz.
