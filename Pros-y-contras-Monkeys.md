## Pruebas Exploratorias con monkeys

### Pros

- Fácil configuración; permite configurar la URL de la página y la cantidad de eventos modificando parámetros del archivo de configuración.
- Fácil puesta en funcionamiento; Basta con clonar el repo, instalar dependencias, modificar el archivo de configuración, arrancar el monkey.
- Eventos aleatorios sin memoria; no depende de estados anteriores, permite llegar a casos de prueba que raramente se le ocurrirían a un tester manual.
- Genera resultados de la prueba; Reporte, screenshots y un video de la ejecución.
- Ejecución de eventos con velocidad configurable; se puede modificar la velocidad de ejecución de eventos en el archivo de config.

### Contras

- Alta tasa de eventos inválidos.
- Alta posibilidad de que el monkey se quede atascado en vistas.
- No genera records de las vistas visitadas durante la prueba.
- Cada sesión de pruebas sobre escribe los resultados de la prueba anterior.
- Requiere mucho tiempo para que el monkey recorra un porcentaje alto de la aplicación.
- No funcionan con páginas que requieran login. (Se debe acondicionar el código para que pasen los login).