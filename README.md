# Proyecto Página Web Ingeniería Económica

Este proyecto es un sitio web estático con `index.html`, `css/custom.css`, `js/fun.js` y recursos en `img/`.

## Despliegue en Netlify

### Opción 1: Netlify Drop
1. Abre https://app.netlify.com/drop
2. Arrastra la carpeta `paginaWeb-IngEconomica` o los archivos del proyecto.
3. Netlify publicará automáticamente el sitio.

### Opción 2: Conectar con GitHub
1. Sube este proyecto a un repositorio en GitHub.
2. En Netlify, crea un nuevo sitio y conéctalo al repositorio.
3. Selecciona la rama principal.
4. En `Build settings`, deja `Build command` vacío y usa `Publish directory` como `.`.

## Notas
- No se necesita Node.js ni compilación.
- El archivo `netlify.toml` ya está configurado para publicar directamente desde la raíz del proyecto.
