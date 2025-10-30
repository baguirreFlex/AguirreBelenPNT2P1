# Conversor de Temperatura

Aplicación Vue.js para convertir temperaturas entre grados Celsius, Fahrenheit y Kelvin.

## Características

- Conversión reactiva de temperaturas (sin necesidad de botones)
- Conversión de Celsius a Fahrenheit y Kelvin
- Soporte para temperaturas negativas
- Colores dinámicos según el rango de temperatura:
  - Azul: temperatura ≤ 0°C
  - Magenta: temperatura > 0°C y < 15°C
  - Rojo: temperatura ≥ 15°C
- Componente de respuestas para preguntas multiple choice

## Estructura del Proyecto

- `src/components/Conversor.vue`: Componente principal para la conversión de temperaturas
- `src/components/Respuestas.vue`: Componente para mostrar respuestas de preguntas multiple choice
- `src/App.vue`: Componente raíz de la aplicación
- `src/main.js`: Punto de entrada de la aplicación


