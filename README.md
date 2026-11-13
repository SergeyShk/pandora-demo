# Pandora · demos guiadas

Prototipos de un salón de belleza «AI-first». Son demos guiadas: responden solo los botones y
mensajes sugeridos, no se envía nada a ningún servidor y todos los nombres, precios y datos
son ficticios.

**Inicio (elige una demo): https://sergeyshk.github.io/pandora-demo/**

| | Demo | De qué va |
|---|---|---|
| 1 | [Un día en Pandora](https://sergeyshk.github.io/pandora-demo/recepcion/) | Una clienta escribe de noche; la recepcionista agenda, cobra el anticipo, pasa a la especialista lo que es de salud, factura y responde la reseña. Seis pasos, con las respuestas en texto o nota de voz. |
| 2 | [Contenido sin estrés](https://sergeyshk.github.io/pandora-demo/contenido/) | Investigación → tres ideas → tres diseños → aprobación en Slack → publicación → resultados a las 48 h y a las 2 semanas. |
| 3 | [Los números del lunes](https://sergeyshk.github.io/pandora-demo/datos/) | Preguntas en lenguaje normal y respuestas con tablas y gráficas; resumen semanal y telemetría de los equipos Venus. |
| 4 | [Tu plan de autocuidado](https://sergeyshk.github.io/pandora-demo/autocuidado/) | Conversación en vez de formulario, plan revisado por la especialista, acompañamiento de cuatro semanas y resumen del mes con la membresía. |
| 5 | [La ficha que se arma sola](https://sergeyshk.github.io/pandora-demo/ficha/) | La ficha de una clienta armada desde siete fuentes, con «rayos X» para ver de dónde salió cada dato y tres propuestas de qué hacer hoy. |
| 6 | [El mapa de tus clientas](https://sergeyshk.github.io/pandora-demo/mapa/) | De qué colonias llegan, cuánto gastan, cada cuánto vuelven y por dónde te encontraron; al final, dónde convendría abrir el segundo salón. |
| 7 | [Tu piel en una foto](https://sergeyshk.github.io/pandora-demo/piel/) | La clienta sube una selfie: la IA detecta el rostro, mide diez parámetros de la piel, respeta su fototipo y propone tratamientos de Pandora con precio y reserva. |
| 8 | [Pandora CRM](https://sergeyshk.github.io/pandora-demo/crm/) | La agenda del salón por cabina y por aparato, con la ficha, los paquetes, la lista de espera y la caja. Un día en cinco momentos: una cancelación que se llena sola y una reserva que la CRM no deja encimar. |

Mientras el repositorio esté en privado, esos enlaces responden 404 y las demos se abren desde el
disco: descarga la carpeta y abre `index.html`. Para volver a publicarlas:
`gh repo edit SergeyShk/pandora-demo --visibility public` y reactivar Pages desde la rama `main`,
carpeta raíz.

Páginas HTML de un solo archivo, sin dependencias salvo las fuentes de Google Fonts.

**Créditos de los materiales.** Las fotos de seguimiento de la demo 5, los retratos de la demo 7 y las imágenes de la
demo 2 son de archivo (Unsplash), no de clientas reales; nombres, edades y resultados son ficticios. La geometría del mapa de la demo 6 —límites de
las alcaldías, avenidas, áreas verdes, agua y aeropuerto— viene de © colaboradores de
OpenStreetMap, simplificada e incrustada en la página; el Bosque de Chapultepec está trazado de
forma aproximada porque no figura como área en OSM.
