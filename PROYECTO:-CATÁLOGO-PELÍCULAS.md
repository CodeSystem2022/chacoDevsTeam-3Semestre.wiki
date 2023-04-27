<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>

# UML

![Laboratorio final Catálogo de peliculas](https://user-images.githubusercontent.com/103543709/234451988-c14565bc-b4d4-42d3-9778-498cfc5267ca.png)

# Clases
## Paquete catalogo_peliculas.dominio.Pelicula.py **(Espinola, Renzo)**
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

## Paquete catalogo_peliculas.servicio.catalogo_peliculas.py **(Valdez, Federico.)**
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

## Paquete catalogo_pelicula  (Gutierrez, Juan Carlos - Ivan, Matias.)
### Clase test_catalogo_peliculas.py 
Programa de gestión de películas
Librerías importadas
from dominio.Pelicula import Pelicula
Importa la clase Pelicula desde el módulo dominio.Pelicula.

from servicio.catalogo_peliculas import CatalogoPeliculas as cp
Importa la clase CatalogoPeliculas desde el módulo servicio.catalogo_peliculas y le asigna el alias cp.

Variables
opcion
Variable que contiene la opción elegida por el usuario en el menú. Inicialmente se inicializa con el valor None.

Ciclo while
while opcion != 4:
Ciclo que se repite mientras la variable opcion sea diferente a 4.

try:
Bloque try que contiene el código que puede generar una excepción.

print("Opciones: ")
Muestra en consola el mensaje "Opciones: ".

print("1. Agregar Pelicula")
Muestra en consola el mensaje "1. Agregar Pelicula".

print("2. Listar las peliculas")
Muestra en consola el mensaje "2. Listar las peliculas".

print("3. Eliminar catalogo de peliculas")
Muestra en consola el mensaje "3. Eliminar catalogo de peliculas".

print("4. Salir")
Muestra en consola el mensaje "4. Salir".

opcion = int(input("Digite una opcion del menu (1-4): "))
Solicita al usuario que ingrese una opción del menú y almacena el valor en la variable opcion. La función input devuelve una cadena de texto que se convierte a entero utilizando la función int.

if opcion == 1:
Si la opción elegida por el usuario es 1, se solicita al usuario el nombre de la película, se crea un objeto de la clase Pelicula con el nombre ingresado y se agrega al catálogo de películas utilizando el método agregar_peliculas de la clase CatalogoPeliculas.

elif opcion == 2:
Si la opción elegida por el usuario es 2, se listan todas las películas almacenadas en el catálogo utilizando el método listar_peliculas de la clase CatalogoPeliculas.

elif opcion == 3:
Si la opción elegida por el usuario es 3, se elimina el archivo de almacenamiento de las películas utilizando el método eliminar_peliculas de la clase CatalogoPeliculas.

except Exception as e:
Bloque except que se ejecuta si se genera una excepción en el bloque try. La excepción se almacena en la variable e.

print(f"Ocurrio un error de tipo: {e}")
Muestra en consola un mensaje de error que indica el tipo de excepción que se ha producido.

opcion = None
Reinicializa la variable opcion con el valor None.

else:
Bloque else que se ejecuta si no se genera ninguna excepción en el bloque try.

`print

GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/PYTHON/Leccion03/catalogo_peliculas