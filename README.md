# mdavila — Portafolio profesional

Sitio web estático desarrollado en HTML, CSS y JavaScript. Está preparado para publicarse en **Netlify** y conectarse con un repositorio de **GitHub**. No requiere instalación, dependencias ni comando de compilación.

## Archivos
- `index.html`: perfil, experiencia, investigación, proyectos, formación, recursos y contacto.
- `styles.css`: identidad visual y diseño adaptable a computadoras, tabletas y móviles.
- `script.js`: menú móvil y actualización automática del año.
- `gracias.html`: confirmación del formulario.
- `img/`: logotipo, favicons e imagen para compartir.
- `netlify.toml`: configuración de publicación y cabeceras.

## Publicar en Netlify mediante GitHub (recomendado)
1. Descomprime el ZIP en tu computadora.
2. En GitHub, crea un repositorio nuevo llamado `mdavila-web`.
3. Sube **el contenido de la carpeta `mdavila-web`** al nivel principal del repositorio. `index.html` debe quedar en la raíz del repositorio, no dentro de una segunda carpeta.
4. Entra a Netlify y selecciona **Add new project / Import an existing project**.
5. Conecta GitHub y autoriza el acceso al repositorio `mdavila-web`.
6. En la configuración de publicación, deja el directorio base vacío, el comando de compilación vacío y el directorio de publicación como `.` (raíz).
7. Publica el sitio. Netlify asignará una dirección gratuita terminada en `netlify.app`.
8. Cada vez que actualices los archivos y hagas `commit` y `push` en GitHub, Netlify volverá a publicar automáticamente.

## Alternativa: publicación manual
Puedes usar Netlify Drop para una primera prueba: arrastra la carpeta descomprimida `mdavila-web` (la que contiene directamente `index.html`) a https://app.netlify.com/drop. Para actualizaciones frecuentes es preferible conectar GitHub.

## Formulario de contacto
El formulario está configurado con `data-netlify="true"`. Después de publicar:
1. En el panel del sitio de Netlify, abre **Forms** y confirma que aparece el formulario `contacto`.
2. Envía un mensaje de prueba desde la web publicada.
3. Configura las notificaciones de nuevos envíos en Netlify para recibir las consultas en el correo que elijas.

## Antes de difundir el sitio
- Comprueba la navegación desde un celular y una computadora.
- Prueba el formulario y los enlaces externos.
- Revisa que el perfil ORCID y los proyectos sigan disponibles.
- Añade publicaciones y materiales solo cuando estén listos para consulta.
- Si más adelante compras un dominio propio, podrás asociarlo desde la configuración de dominios de Netlify.

## Privacidad
La página no publica el teléfono ni el correo personal que aparecen en el CV. El contacto se realiza mediante el formulario. El ORCID sí se muestra como identificador académico público. No se incluye el CV completo como descarga.

