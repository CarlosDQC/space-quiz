# Rumbo a las estrellas — Quiz espacial

Un cuestionario interactivo en español sobre exploración espacial. La aplicación incluye diez preguntas, respuestas con puntuación y datos informativos, una barra de progreso y una pantalla de resultados.

## Ejecutar localmente

No requiere dependencias, instalación ni servidor web. Abre `index.html` directamente en un navegador.

## Despliegue en GitHub Pages

El workflow de GitHub Actions prepara el sitio estático y lo despliega cuando hay cambios en `main`. También se puede iniciar manualmente desde la pestaña **Actions**. No hace falta un paso de compilación: la aplicación completa está en `index.html`.

En el repositorio, configura **Settings → Pages → Build and deployment → Source** como **GitHub Actions**. El workflow declara los permisos necesarios para publicar el artefacto (`pages: write` y `id-token: write`); no es necesario conceder permisos de escritura al repositorio completo.
