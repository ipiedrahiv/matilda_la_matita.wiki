# Reglas de programación

## Controladores
* No se harán echo desde los controladores.
* Toda ruta debe estar asociada a un controlador.
* Todos los controladores deben extender **Controller**.

## Modelos
* Todos los modelos deben extender **Model**.
* Todos los modelos deben tener set y gets para los atributos.
* Los datos que son enviados de los controladores a las vistas son enviadas a través de un arreglo.

## Vistas
* Toda vista estará definida en un archivo tipo **.blade.php** no se aceptará ni **.php** ni **.html**.
* No se usarán etiquetas de php dentro de las vistas.
* Todas las vistas deben heredar de **app.blade.php**, o en caso de ser necesario de un padre más cercano, es decir, que herede de **app.blade.php**.

## Migraciones
* Se usará el sistema de migraciones de Laravel para manejar la base de datos.
* Cualquier método que cree objetos en la base de datos debe ser validado, tanto desde la vista como desde el modelo.
