# Alexandra Ferrera · Diseño y desarrollo web

Web profesional de Alexandra Ferrera, diseñadora y desarrolladora web en Jerez de la Frontera: https://www.alexandraferrera.es. La identidad visual sigue siendo la de ALX (logotipo, colores y estilo).

Web estática hecha a mano con HTML5, CSS3 y un poco de JavaScript (solo para las galerías de proyectos y el botón de volver arriba), sin dependencias ni proceso de compilación. Se publica en Netlify automáticamente con cada cambio en la rama `main`.

## Estructura

```
index.html          Inicio
sobre-mi.html       Sobre mí
servicios.html      Servicios y precios para negocios
proyectos.html      Todos los proyectos
agencias.html       Colaboración con agencias, estudios y consultoras
contacto.html       Contacto (formulario con Netlify Forms)
gracias.html        Confirmación tras enviar el formulario
aviso-legal.html    Aviso legal
privacidad.html     Política de privacidad
cookies.html        Política de cookies
css/styles.css      Estilos de toda la web, ordenados por secciones
js/main.js          Galerías de proyectos (botones, contador y vista ampliada de imágenes y vídeos) y botón de volver arriba
fonts/              IBM Plex Mono (500 y 600) alojada en la web, con su licencia OFL
img/marca/          Logotipos ALX en SVG, foto de Alexandra e imagen para redes (Open Graph)
img/proyectos/      Capturas de proyectos en WebP
video/              Vídeos de recorrido de Tubesan, Omaïlab y The Dragon Chamber Games, cada uno con su portada en WebP
netlify.toml        Configuración de publicación, cabeceras de seguridad y caché
```

## Trabajar en local

Abre la carpeta en VS Code y usa la extensión Live Server, o abre `index.html` en el navegador.

## Publicar cambios

1. Guarda los cambios.
2. En VS Code, panel Control de código fuente: escribe un mensaje y haz Commit.
3. Pulsa Sync / Push. Netlify publica la nueva versión en un minuto.

## Convenciones

- Colores, tipografías y espaciados se definen como variables en `:root` (`css/styles.css`).
- Clases con nomenclatura tipo BEM: `bloque__elemento--variante`.
- El cuadrado coral solo marca las etiquetas de sección (`.eyebrow`). Las listas usan el guion malva (`.list`).
- Imágenes nuevas en WebP, con `width`, `height` y `alt` descriptivo.
- Enlaces internos con `.html` (así funcionan en local). Netlify los publica sin la extensión, y por eso canonical, og:url y sitemap usan la versión sin `.html`.
- La política de seguridad de `netlify.toml` solo permite recursos de la propia web. Si se añade un servicio externo (analítica, reservas...), hay que añadir su dominio allí.
- Imágenes y vídeos se guardan un día en el navegador: si sustituyes un archivo con el mismo nombre, quien ya lo vio puede tardar hasta un día en ver el nuevo.

## Dominio y correo

- Dirección principal: `https://www.alexandraferrera.es`. `alexandraferrera.es` redirige a ella porque está marcada como dominio principal en Netlify, y `alx-estudioweb.netlify.app` por la regla de `netlify.toml`.
- El dominio está en Hostinger y su DNS se gestiona allí, porque el correo (`hola@alexandraferrera.es`) funciona con él. Para la web solo hay dos registros: `A` en `@` hacia el balanceador de Netlify y `CNAME` en `www` hacia `alx-estudioweb.netlify.app`. No se tocan los registros MX ni TXT.
- Si cambia el dominio, hay que sustituirlo en canonical, og:url, og:image, datos estructurados (`index.html`), `sitemap.xml` y `robots.txt`.

## Pendiente

Busca `PENDIENTE` en el código:

- `privacidad.html`: actualizar los datos que se recogen si cambia el formulario y confirmar la garantía de transferencia de Netlify y Google.

Comprobado el 29/10/2026: ninguna página publicada instala cookies (ni cabeceras `Set-Cookie` ni `document.cookie`).
