<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>

# Clases
## Paquete dominio **(Espinola, Renzo)**
### Métodos
__init__(self, nombre)
Método constructor de la clase. Recibe como parámetro el nombre de la película y lo asigna al atributo de instancia _nombre.

__str__(self)
Método que devuelve una cadena de texto con la representación en formato de texto de la película. Esta cadena incluirá el prefijo "Pelicula: " seguido del nombre de la película.

nombre(self)
Método getter que devuelve el nombre de la película.

nombre(self, nombre)
Método setter que recibe un nombre y lo asigna al atributo de instancia _nombre.

### Atributos
_nombre
Atributo de instancia que contiene el nombre de la película.

### Decoradores
@property
Decorador que convierte el método nombre en una propiedad. Esto permite acceder al valor del atributo _nombre a través de la sintaxis de acceso a una propiedad, es decir, como si se tratara de un atributo común y corriente.

@nombre.setter
Decorador que convierte el método nombre en un método setter para la propiedad nombre. Esto permite modificar el valor del atributo _nombre a través de la sintaxis de asignación a una propiedad.

## Paquete servicio **(Valdez, Federico.)**
### Atributos 
ruta_archivo
Atributo de clase que contiene la ruta del archivo donde se almacenarán las películas.

### Métodos
agregar_peliculas(cls, pelicula)
Método de clase que recibe como parámetro un objeto de la clase Pelicula y lo agrega al archivo definido en el atributo ruta_archivo. El método utiliza un bloque with para abrir el archivo en modo de escritura y asegurarse de que se cierre automáticamente al salir del bloque.

listar_peliculas(cls)
Método de clase que lee el archivo definido en el atributo ruta_archivo y muestra por consola una lista de todas las películas almacenadas en él. El método utiliza un bloque with para abrir el archivo en modo de lectura y asegurarse de que se cierre automáticamente al salir del bloque.

eliminar_peliculas(cls)
Método de clase que elimina el archivo definido en el atributo ruta_archivo. Utiliza la función remove del módulo os para eliminar el archivo. Muestra por consola un mensaje indicando el nombre del archivo que ha sido eliminado.

### Decoradores
@classmethod
Decorador que convierte los métodos agregar_peliculas, listar_peliculas y eliminar_peliculas en métodos de clase. Esto significa que estos métodos pueden ser invocados directamente desde la clase sin necesidad de instanciarla previamente. El primer parámetro de estos métodos (cls) hace referencia a la clase en sí misma.