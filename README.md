# Radio Mundial

Escucha miles de emisoras de radio en directo de todo el mundo, desde el navegador.

**Abrir la radio:** https://trastorillo.github.io/RadioMundial/ · [English](https://trastorillo.github.io/RadioMundial/en/) · [Italiano](https://trastorillo.github.io/RadioMundial/it/)

## Qué puedes hacer

- Elegir un país y escuchar sus emisoras, o pulsar **🎲 Emisora aleatoria** o **🌍 Cualquier país**.
- Filtrar por secciones: noticias, deportes, tertulia, pop, rock, latina, electrónica, clásica, jazz y más.
- Ver en una bola del mundo desde dónde emite la emisora y qué hora es allí.
- Hablar con otros oyentes en el chat de IRC de cada emisora (red Libera.Chat).
- **🔗 Compartir** la emisora por WhatsApp u otras apps: tu amigo entra en la misma emisora y en la misma sala de chat.
- Usarla en español, inglés o italiano.

Si una emisora no tiene señal, la radio prueba otra dirección y, si tampoco funciona, pasa sola a la siguiente.

## Cómo está hecha

Es una página estática, sin servidor propio: HTML, CSS y JavaScript. `en/` e `it/` son la misma página en otro idioma.

| Archivo | Para qué sirve |
| --- | --- |
| `index.html`, `en/index.html`, `it/index.html` | La radio, en español, inglés e italiano |
| `earth.jpg` | Foto de satélite de la Tierra para la bola del mundo |
| `countries-110m.json` | Fronteras de los países para la bola del mundo |
| `tz.js` | Saber la zona horaria de un punto del mapa, para mostrar la hora local |

## Créditos

- Emisoras: [Radio Browser](https://www.radio-browser.info), directorio abierto de emisoras.
- Foto de la Tierra: NASA Blue Marble.
- Fronteras: [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth).
- Zonas horarias: [tz-lookup](https://github.com/darkskyapp/tz-lookup-oss).
- Localización aproximada: [OpenStreetMap Nominatim](https://nominatim.openstreetmap.org).
- Chat: [Libera.Chat](https://libera.chat).

¿Te gusta? [Invítame a un café en Ko-fi](https://ko-fi.com/trastorillo) ☕

## Licencia

El código está bajo licencia MIT (ver `LICENSE`).
