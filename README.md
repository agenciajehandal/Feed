# Feed de contenido — Agencia J. E. Handal


## El sitio

**https://contenidoajeh.netlify.app**

Se despliega solo: cada push a `main` en
`github.com/agenciajehandal/Feed` dispara la compilacion en Netlify.
Para comprobar que termino, basta comparar el `index.html` en vivo
contra el local; deben pesar lo mismo.

Presentación del plan de contenido de Instagram: las publicaciones montadas en la
parrilla real, vista desde la pantalla de un celular, con el caption de cada una,
su traducción al español y la fecha sugerida de publicación.

**Al tocar cualquier arte de la parrilla se abre la publicación completa**, como en
Instagram: el arte completo, la fila de acciones, los «Me gusta» y el caption cortado
justo donde Instagram lo corta, con su «… más» para expandirlo. Si la publicación es
un video, arranca sola y se detiene al salir. Se vuelve con la flecha de atrás o con
la tecla Esc.

Sitio estático, sin dependencias. Las imágenes van incrustadas dentro de
`index.html`; los videos se sirven desde `video/`. El `index.html` **no se edita a
mano**: lo genera `_fuente/build.py`, documentado en `_fuente/README.md`.

## Contenido

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La presentación completa (1.9 MB), generada |
| `_fuente/` | El generador: datos, plantilla y artes originales |
| `video/` | Los videos del feed, en 720×1280 |
| `og.png` | Miniatura que aparece al compartir el enlace por WhatsApp, Facebook o LinkedIn |
| `icon.png` | Ícono de la pestaña del navegador |
| `netlify.toml` | Encabezados de caché y bloqueo de buscadores |
| `robots.txt` | Impide que los buscadores indexen la presentación |

## Publicar en Netlify

### Opción 1 — arrastrar la carpeta (la más rápida, sin cuenta técnica)

1. Entre a **app.netlify.com/drop**
2. Arrastre **esta carpeta completa** (`feed-jehandal-netlify`) a la ventana
3. Netlify le devuelve un enlace tipo `https://algo-random-123.netlify.app`
4. En *Site configuration → Change site name* le puede poner algo legible,
   por ejemplo `contenidoajeh`

Ese enlace ya se puede repartir. Cualquiera que lo tenga entra sin contraseña.

### Opción 2 — línea de comandos

Requiere Node.js instalado.

```bash
npm install -g netlify-cli
```

```bash
netlify deploy --dir "C:\Claude\mockups\feed-jehandal-netlify" --prod
```

## Actualizar

Cambie `index.html` y vuelva a arrastrar la carpeta (o repita el `netlify deploy`).
Se mantiene la misma dirección.

## Dos ajustes que puede necesitar

**Si la miniatura no sale en WhatsApp.** Algunos lectores de enlaces exigen una
dirección absoluta. Abra `index.html`, busque la línea:

```html
<meta property="og:image" content="og.png">
```

y reemplácela por la dirección completa de su sitio ya publicado:

```html
<meta property="og:image" content="https://contenidoajeh.netlify.app/og.png">
```

**Si quiere restringir quién entra.** El enlace de Netlify es público para quien lo
tenga. Para pedir contraseña se necesita el plan Pro de Netlify
(*Site configuration → Access control → Password protection*).

---

## Notas de revisión

**1. Instagram es cronológico: la casilla 01 es lo último que se publica.**
La publicación más antigua queda de última en la parrilla, no de primera. El panel
de la derecha sigue ese mismo orden, de la más reciente a la más antigua. Si
prefiere leerlo como calendario, se invierte entero.

**2. El caption se corta a los 125 caracteres.**
Instagram muestra hasta ahí y pone «… más». Conviene redactar de modo que a esa
altura termine una frase y no una palabra a medias; el generador no lo hace solo,
pero el corte se ve en el panel.

**3. La parrilla es 4:5, no cuadrada.**
Un arte de 1080×1350 entra completo. Una portada de video 9:16 no cabe: se recorta
a 4:5 con anclaje centrado, igual que hace Instagram con un Reel.

**4. Las historias destacadas tienen límite de nombre.**
Instagram muestra unos 10 caracteres. Ubicación, Contactos, Marcas y Servicios
caben; «Misión y Visión» o «Marcas que Distribuimos» aparecerían truncados.
