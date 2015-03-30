# Web Server

Por defecto Rails viene con `WEBBrick`, el problema de este es que **no es concurrente**. Como consecuencia es un mal candidato para entornos de *production*. 

Existen múltiples alternativas, en este caso se sugerirá usar **[Puma](https://github.com/puma/puma)**

Cabe mencionar que requiere un poco de configuración para hacer que el servidor de la app empiece con Puma. Una opción es usar **[Foreman](https://github.com/ddollar/foreman)** tanto para *development* y *production*, este último depende de cómo sea el deployment.

