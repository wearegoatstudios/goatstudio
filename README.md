# GOAT Studios — sitio web

Copia exportada, lista para alojarse fuera de Claude, del sitio publicado como Artifact. **Ningún diseño, color, sección, imagen ni video fue modificado** — es el mismo sitio, solo reorganizado en archivos estándar para poder subirlo a GitHub Pages con dominio propio.

## Qué tipo de proyecto es

Es un sitio **estático** de una sola página: HTML + CSS + JavaScript "vanilla" (sin frameworks). No es un proyecto React ni Vite, así que no necesita `package.json`, `npm install` ni ningún paso de build — se sube tal cual y funciona.

La única dependencia externa es la tipografía, cargada desde Google Fonts (`fonts.googleapis.com`) por `<link>` en el `<head>`. No hay ninguna dependencia del entorno de Claude: el archivo `index.html` es un documento HTML5 completo y autónomo (`<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`), y todas las imágenes y videos se cargan como archivos propios dentro de `assets/`, no como `data:` embebido ni desde ningún dominio de Claude.

## Qué cambió respecto a la versión de Claude Artifact

Únicamente la **forma de empaquetar** los archivos, nunca el diseño:

- En Claude, todo (videos, fotos, logo, textura de grano) estaba embebido como base64 dentro de un único archivo HTML de ~8 MB, porque así lo requiere el entorno de Artifact.
- Acá, esos mismos archivos originales (sin recodificar, sin perder calidad) se extrajeron a una carpeta `assets/`, y el HTML los referencia por ruta relativa. Resultado: el mismo sitio pixel por pixel, pero como `index.html` liviano (37 KB) + assets aparte — la forma normal de armar un sitio para Git/GitHub Pages.
- Se agregaron `<!DOCTYPE html>`, `<html>`, `<body>` y un `<meta name="viewport">` explícitos. En Claude Artifact estas etiquetas las agrega automáticamente el visor al publicar; fuera de Claude hacen falta para que el sitio sea un documento válido y para que el diseño responsive (mobile) funcione.
- Se agregó un favicon (usando el ícono de la marca) y una meta-descripción para buscadores. Son metadatos invisibles, no afectan el diseño.

Verifiqué el resultado sirviendo esta misma carpeta con un servidor HTTP local y revisando visualmente cada sección, el modal de detalle de un video y el estado activo de los "principios" — todo se ve y funciona igual que en la versión publicada.

## Estructura de archivos

```
goat-studios-site/
├── index.html          → el sitio completo (HTML + CSS + JS en un solo archivo)
├── CNAME               → dominio personalizado para GitHub Pages (goatstudio.com.ar)
├── .nojekyll            → le dice a GitHub Pages que no procese el sitio con Jekyll
├── README.md           → este archivo
└── assets/
    ├── video/           → los 9 clips de portfolio (recortados a ~10s, sin audio, tal como están en el sitio)
    │   ├── goat-concepto.mp4
    │   ├── goat-perfume.mp4
    │   ├── demo-food.mp4
    │   ├── rolex.mp4
    │   ├── cartier.mp4
    │   ├── tagheuer.mp4
    │   ├── bvlgari.mp4
    │   ├── citizen.mp4
    │   └── seiko.mp4
    └── img/
        ├── goat-concepto-poster.jpg   → frame de portada de cada video (uno por clip)
        ├── goat-perfume-poster.jpg
        ├── demo-food-poster.jpg
        ├── rolex-poster.jpg
        ├── cartier-poster.jpg
        ├── tagheuer-poster.jpg
        ├── bvlgari-poster.jpg
        ├── citizen-poster.jpg
        ├── seiko-poster.jpg
        ├── oscura.jpg                 → mosaico de la sección Estudio (Línea Oscura)
        ├── hypercar.jpg               → mosaico de la sección Estudio (concepto propio)
        ├── rolex-dial.jpg             → mosaico de la sección Estudio (Islas Group)
        ├── logo.png                   → isologo GOAT (header)
        ├── icon.png                   → ícono/cabra (footer, marquee, favicon)
        └── grain.svg                  → textura de grano usada como overlay
```

Ningún asset queda fuera de esta carpeta: todo lo que el sitio usa está acá, o se carga desde Google Fonts (la única dependencia externa, y es normal/gratuita).

## Cómo publicarlo en GitHub Pages con goatstudio.com.ar

1. **Crear el repositorio.** En GitHub, creá un repositorio nuevo (público; GitHub Pages con dominio propio funciona en cuentas free con repos públicos). Subí el contenido de esta carpeta (`index.html`, `CNAME`, `.nojekyll`, `assets/`) a la rama `main`, en la raíz del repo.

2. **Activar GitHub Pages.** En el repo: `Settings → Pages`. En "Build and deployment" elegí `Deploy from a branch`, rama `main`, carpeta `/ (root)`. Guardá.

3. **Configurar el dominio en GitHub.** En esa misma pantalla de Pages, en "Custom domain" escribí `goatstudio.com.ar` y guardá (esto vuelve a escribir el archivo `CNAME`, que ya viene incluido). Marcá "Enforce HTTPS" una vez que el certificado esté disponible (puede tardar un rato tras configurar el DNS).

4. **Configurar el DNS en NIC.AR.** Como `goatstudio.com.ar` es un dominio raíz (sin `www`), GitHub Pages requiere registros **A** apuntando a sus IPs. Entrá al panel de DNS de tu dominio en nic.ar (o donde administres el DNS) y creá estos 4 registros tipo `A` sobre el host raíz (`@`):

   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

   Si además querés que `www.goatstudio.com.ar` funcione y redirija, agregá un registro `CNAME` para el host `www` apuntando a `TU-USUARIO.github.io` (reemplazando por tu usuario/organización de GitHub).

5. **Esperar la propagación.** Puede tardar desde minutos hasta un par de horas. Cuando GitHub detecte el DNS correcto, el dominio va a quedar "verified" en la pantalla de Pages y se va a poder activar HTTPS.

No hace falta ningún build, Actions, ni Node — es HTML/CSS/JS plano, así que el paso 1 (subir los archivos) y el paso 2 (activar Pages) son, en rigor, los únicos imprescindibles; el resto es la configuración del dominio.

## Si más adelante querés seguir editando el sitio con Claude

Los cambios de diseño conviene seguir haciéndolos sobre la versión publicada como Artifact (para mantener el flujo de vista previa que ya venimos usando) y volver a generar esta exportación al final, así el sitio en `goatstudio.com.ar` y el Artifact no se desincronizan. Si lo que cambia es solo contenido (texto, un link, un video nuevo), también se puede editar `index.html` directamente en este proyecto exportado — es HTML común, no requiere Claude para tocarlo.
