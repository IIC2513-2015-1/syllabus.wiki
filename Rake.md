Es un administrador/ejecutor de tareas para Rails.

# Comandos útiles

```shell
rake db:create  # Crea la base de datos según lo especificado en database.yml
rake db:migrate  # Realiza todas las migraciones pendientes
rake db:rollback # Revierte la última migración (si es posible) en caso de que nos hayamos equivocado en algo, se puede hacer cuantas veces se quiera.
rake db:drop  # Borra la base de datos
rake db:setup  # Crea, migra y hace "db:seed" a la base de datos
rake db:reset  # Ejecuta "db:drop" y luego "db:setup"
rake db:seed  # Ejecuta el archivo db/seed.rb