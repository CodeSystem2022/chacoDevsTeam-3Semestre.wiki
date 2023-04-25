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