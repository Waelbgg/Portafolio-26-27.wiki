# Portfolio de Wael Boutafah Jebari

Wiki del repositorio base del portfolio: aquí se explica qué contiene, cómo mantenerlo actualizado y dónde se publica.

## Repositorios y publicaciones

- **Repositorio base:** [Waelbgg/Portafolio-26-27](https://github.com/Waelbgg/Portafolio-26-27). Conserva los archivos fuente.
- **Firebase:** [portafolio-wael-jebari.web.app](https://portafolio-wael-jebari.web.app/).
- **GitHub Pages:** [waelbgg.github.io](https://waelbgg.github.io/). Comprueba en Settings → Pages del repositorio Waelbgg.github.io si está activo y qué rama publica.

GitHub Pages está desactivado en este repositorio base. Los repositorios no se sincronizan automáticamente: los cambios deben publicarse también en el destino correspondiente.

## Contenido

Web estática adaptable a móvil con presentación, proyectos, tecnologías, trayectoria, CV y contacto. Incluye **DAW OS — Classroom Sync**, **CV Responsive**, **Portfolio web** e IA y automatización con ChatGPT, Claude y GitHub Copilot. El CV tiene vista previa y descarga PDF.

La demo de DAW OS utiliza datos ficticios y permite filtrar tareas, simular sincronización y consultar el registro de actividad. No se conecta a Classroom ni a Notion. La sincronización completa del proyecto real sigue pendiente de validación.

## Archivos principales

- index.html: estructura y contenido.
- style.css: estilos responsive.
- portfolio.js: interacciones generales.
- daw-demo.js: demo interactiva de DAW OS.
- Carpetas de recursos: imágenes y PDF del CV. Conserva las rutas relativas.

## Actualización

1. Trabaja en la rama principal configurada para este repositorio.
2. Edita los archivos fuente conservando nombres y rutas de recursos.
3. Revisa la web, la navegación y el diseño móvil abriendo index.html.
4. Haz un commit descriptivo y súbelo. Si trabajas en otra rama, abre un pull request hacia la principal.
5. Para reflejar cambios en una web publicada, actualiza también su destino de despliegue. No hay sincronización automática configurada por defecto.

## Despliegue y mantenimiento

La versión de Firebase está enlazada arriba. Para GitHub Pages, revisa Settings → Pages de Waelbgg.github.io. No actives Pages en este repositorio base salvo que quieras cambiar su función. Mantén README y enlaces actualizados, y no presentes la demo de DAW OS como una integración real ni la sincronización como validada.