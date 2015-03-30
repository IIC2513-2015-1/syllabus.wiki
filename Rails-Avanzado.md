# Web Server

Por defecto Rails viene con `WEBBrick`, el problema de este es que **no es concurrente**. Como consecuencia es un mal candidato para entornos de *production*. 

Existen múltiples alternativas, en este caso se sugerirá usar **[Puma](https://github.com/puma/puma)**

Cabe mencionar que requiere un poco de configuración para hacer que el servidor de la app empiece con Puma. Una opción es usar **[Foreman](https://github.com/ddollar/foreman)** tanto para *development* y *production*, este último depende de cómo sea el deployment.

# Caché

Estar generando los `HTML` y `JSON` (para el caso de las API) para cada solicitud puede resultar costo para el servidor pues necesita estar consultando constantemente la base de datos y generando archivos. Esto puede ser ineficiente si sabemos que las requests más recurrentes apuntan a recursos que cambian poco en el tiempo.

Más información en: http://edgeguides.rubyonrails.org/caching_with_rails.html

# Optimización de consultas

Supongamos un recurso `Person` que tiene una asociación `has_many :jobs` y con datos suficientes para este ejemplo. 

Al hacer lo siguiente, estamos **haciendo dos consultas** a la base de datos:
```ruby
Person.find_by_id(42).jobs
```
Consultas efectuadas pre-optimización:
* La primera es para encontrar a la persona con `id` igual a `42`.
* La segunda es para encontrar los `jobs` asociados a esa persona.

Sería ideal poder efectuar todo eso en una simple consulta. Para esto usamos `eager_load`:

```ruby
Person.eager_load(:jobs).find_by_id(42).jobs
```

Con esto solo estamos haciendo una sola consulta :ok_hand: 

