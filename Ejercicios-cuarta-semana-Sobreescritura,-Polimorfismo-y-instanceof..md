<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>

# Proyecto Sobreescrituta
## Paquete: domain
### Clase: Empleado.java
#### Valladares, Juan Ignacio.
##### Atributos:

nombre: variable protegida de tipo String que almacena el nombre del empleado.
sueldo: variable protegida de tipo double que almacena el sueldo del empleado.
Los atributos están definidos como protegidos, lo que significa que son accesibles para la clase Empleado y cualquier clase que extienda Empleado.

##### Constructor:

Empleado(String nombre, double sueldo): constructor que toma dos parámetros: nombre y sueldo, y los utiliza para inicializar los atributos nombre y sueldo.
El constructor es público y se utiliza para crear objetos de la clase Empleado. Cuando se crea un objeto de la clase Empleado, se deben proporcionar valores para el nombre y el sueldo.

##### Métodos:

obtenerDetalles(): método público que devuelve una cadena de caracteres que contiene los detalles del empleado, incluyendo su nombre y sueldo. Este método se utiliza para obtener una representación textual de los detalles del empleado.

getNombre(): método público que devuelve el valor de la variable protegida nombre.

setNombre(String nombre): método público que toma un parámetro de tipo String y lo utiliza para establecer el valor de la variable protegida nombre.

getSueldo(): método público que devuelve el valor de la variable protegida sueldo.

setSueldo(double sueldo): método público que toma un parámetro de tipo double y lo utiliza para establecer el valor de la variable protegida sueldo.

Los métodos de acceso (getters) y de modificación (setters) se utilizan para acceder a los atributos de la clase Empleado desde otras clases. En particular, los métodos getNombre(), getSueldo() y obtenerDetalles() permiten a otras clases obtener información sobre el empleado, mientras que los métodos setNombre() y setSueldo() permiten a otras clases actualizar la información del empleado.

### Clase: Gerente.java
#### Espinola, Renzo.

##### Atributos:

departamento: variable privada de tipo String que almacena el departamento al que pertenece el gerente.
El atributo departamento está definido como privado, lo que significa que solo es accesible dentro de la clase Gerente.

##### Constructor:

Gerente(String nombre, double sueldo, String departamento): constructor que toma tres parámetros: nombre, sueldo y departamento. El constructor utiliza la palabra clave super para llamar al constructor de la clase Empleado y pasar los valores de nombre y sueldo. El valor del parámetro departamento se utiliza para inicializar el atributo departamento de la clase Gerente.
El constructor es público y se utiliza para crear objetos de la clase Gerente. Cuando se crea un objeto de la clase Gerente, se deben proporcionar valores para el nombre, el sueldo y el departamento.

##### Métodos:

obtenerDetalles(): método público que devuelve una cadena de caracteres que contiene los detalles del gerente, incluyendo su nombre, sueldo y departamento. Este método sobrescribe el método obtenerDetalles() de la clase Empleado para agregar información adicional sobre el departamento del gerente.
Los métodos de acceso (getters) y de modificación (setters) heredados de la clase Empleado también están disponibles en la clase Gerente. En particular, los métodos getNombre(), getSueldo(), setNombre() y setSueldo() se pueden utilizar para acceder y actualizar los atributos heredados de la clase Empleado.

En resumen, la clase Gerente extiende la funcionalidad de la clase Empleado al agregar un atributo específico de Gerente y proporcionar un método para obtener detalles que incluya información adicional sobre el departamento. El constructor de la clase Gerente utiliza el constructor de la clase Empleado a través de la palabra clave super para inicializar los atributos heredados de la clase Empleado.