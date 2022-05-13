| Herramienta | Ventajas                                                                                                                                                                                                                                                | Desventajas                                                                                                                                                                                                                                                                                                                                                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ResembleJS  | *   Familiaridad con lenguaje Javascript.
*   Facilidad de extesión de las funcionalidades
*   Curva de aprendizaje.
*   Las diferencias son resaltadas con colores lo cual facilita el análisis.
*   Soporta regresión visual para varios navegadores. | *   No se integra con Cypress out-of-the-box.
*   El reporte de la regresión debe ser elaborado por el tester con código HTML embebido.
*   La comparación de las imágenes se basa en pixels y colores.                                                                                                                                                                                                                    |
| Cypress     | *   Configuración
*   Familiaridad con lenguaje Javascript.
*   Amplia documentación.
*   Curva de aprendizaje.
*   Flexibilidad para manipular/recorrer el DOM.
*   Flexibilidad para tomar screenshots en los steps.                                  | *   Únicamente se puede utilizar para pruebas de aplicaciones Web.
*   En algunos casos la descripción de los errores no es clara.
*   Para integrar los escenarios con ResembleJS se deben incorpor plugins para que no se generen excepciones durante la ejecución.
*   En algunos escenarios se presentan inconsistencias en la ejecución cuando la prueba es lanzada desde la terminal vs cuando se lanza dede la GUI. |