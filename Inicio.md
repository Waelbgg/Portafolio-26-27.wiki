# Portfolio de Wael Boutafah Jebari

Esta Wiki documenta el repositorio base del portfolio, su contenido y el flujo recomendado para mantenerlo actualizado.

## Repositorios y publicaciones

- **Repositorio base:** [Waelbgg/Portafolio-26-27](https://github.com/Waelbgg/Portafolio-26-27). Conserva los archivos fuente del portfolio.
- **Portfolio publicado en Firebase:** [portafolio-wael-jebari.web.app](https://portafolio-wael-jebari.web.app/).
- **GitHub Pages:** [waelbgg.github.io](https://waelbgg.github.io/). La publicación debe comprobarse en la configuración de Pages del repositorio Waelbgg.github.io.
- **Estado de Pages en este repositorio:** desactivado según la configuración revisada. Este repositorio sirve como base y no se ha activado aquí GitHub Pages.

Los repositorios no se sincronizan automáticamente. Los cambios deben copiarse o publicarse mediante un flujo de trabajo configurado expresamente.

## Qué contiene el portfolio

El sitio es una web estática adaptable a móvil. Incluye presentación, proyectos, tecnologías, trayectoria, CV y contacto. Entre sus proyectos se encuentran **DAW OS — Classroom Sync**, **CV Responsive** y **Portfolio web**. El apartado de IA y automatización presenta ChatGPT, Claude y GitHub Copilot.

El CV dispone de vista previa y descarga en PDF. El proyecto DAW OS incluye ficha técnica, arquitectura, roadmap y una demo interactiva. La demo utiliza datos ficticios, permite filtrar tareas, simular sincronización y consultar un registro de actividad. No se conecta a Google Classroom ni a Notion. La sincronización completa del proyecto real sigue pendiente de validación.

## Archivos principales

- index.html: contenido y estructura de la web.
- style.css: estilos y adaptación a distintos tamaños de pantalla.
- portfolio.js: interacciones generales del portfolio.
- daw-demo.js: lógica de la demo interactiva de DAW OS.
- Recursos gráficos y PDF del CV: se mantienen en sus carpetas del proyecto; conserva las rutas relativas usadas por la web.

## Cómo actualizarlo

1. Trabaja sobre la rama principal configurada actualmente para el repositorio.
2. Modifica los archivos fuente y conserva las rutas relativas de imágenes, scripts y documentos.
3. Comprueba la web abriendo index.html y revisa la navegación y la vista móvil.
4. Guarda los cambios con un commit descriptivo y súbelos a GitHub. Si trabajas en una rama aparte, abre un pull request hacia la rama principal.
5. Si quieres que la versión publicada refleje los cambios, actualiza también el repositorio o el sistema de despliegue que corresponda; no hay sincronización automática por defecto.

## Despliegue

La versión de Firebase está disponible en el enlace anterior. Para GitHub Pages, consulta Settings → Pages dentro de Waelbgg.github.io y confirma qué rama o carpeta publica el sitio. No actives Pages en este repositorio base salvo que se decida expresamente cambiar su función.

## Mantenimiento

- Mantén el README alineado con el estado real del repositorio y sus publicaciones.
- No presentes la demo como una integración real con Classroom o Notion.
- No afirmes que la sincronización completa de DAW OS está terminada hasta validarla.
- Revisa los enlaces y recursos del CV después de mover archivos.