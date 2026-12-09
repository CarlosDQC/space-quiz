# Instrucciones del proyecto

## Estructura y arquitectura

- La aplicación completa vive en `index.html`: contenido, estilos CSS y lógica JavaScript están en el mismo archivo.
- El arreglo `questions` contiene el cuestionario. `renderQuestion()` dibuja las opciones; `selectAnswer()` gestiona la puntuación y la retroalimentación; `showResults()` presenta el resultado.
- La interfaz pasa por tres pantallas: introducción, preguntas y resultados. Conserva este flujo y el reinicio al modificar el cuestionario.

## Comandos

- No hay dependencias, scripts de build, linter ni runner de pruebas configurados.
- Para ejecutar la aplicación, abre `index.html` directamente en un navegador; no necesita servidor.
- Para comprobar cambios interactivos, prueba el recorrido en un navegador: inicio, respuestas correctas e incorrectas, resultado y reinicio.

## Convenciones del proyecto

- Mantén la aplicación autónoma: no añadas pasos de instalación ni dependencias externas sin necesidad.
- El texto visible y las preguntas están en español; conserva el idioma y la estructura actual de las preguntas (`question`, `answers`, `correct`, `fact`).
- La apariencia debe seguir adaptándose al tema del sistema mediante `prefers-color-scheme`; las animaciones deben respetar `prefers-reduced-motion`.
- Mantén accesibles los controles de teclado, el foco visible y los anuncios de progreso y retroalimentación.
