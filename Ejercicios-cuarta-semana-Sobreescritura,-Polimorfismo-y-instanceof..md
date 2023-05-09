<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>

# Paquete: domain
## Clase: Empleado.java
### Valladares, Juan Ignacio.
#### Atributos:

nombre: variable protegida de tipo String que almacena el nombre del empleado.
sueldo: variable protegida de tipo double que almacena el sueldo del empleado.
Los atributos están definidos como protegidos, lo que significa que son accesibles para la clase Empleado y cualquier clase que extienda Empleado.

#### Constructor:

Empleado(String nombre, double sueldo): constructor que toma dos parámetros: nombre y sueldo, y los utiliza para inicializar los atributos nombre y sueldo.
El constructor es público y se utiliza para crear objetos de la clase Empleado. Cuando se crea un objeto de la clase Empleado, se deben proporcionar valores para el nombre y el sueldo.

#### Métodos:

obtenerDetalles(): método público que devuelve una cadena de caracteres que contiene los detalles del empleado, incluyendo su nombre y sueldo. Este método se utiliza para obtener una representación textual de los detalles del empleado.

getNombre(): método público que devuelve el valor de la variable protegida nombre.

setNombre(String nombre): método público que toma un parámetro de tipo String y lo utiliza para establecer el valor de la variable protegida nombre.

getSueldo(): método público que devuelve el valor de la variable protegida sueldo.

setSueldo(double sueldo): método público que toma un parámetro de tipo double y lo utiliza para establecer el valor de la variable protegida sueldo.

Los métodos de acceso (getters) y de modificación (setters) se utilizan para acceder a los atributos de la clase Empleado desde otras clases. En particular, los métodos getNombre(), getSueldo() y obtenerDetalles() permiten a otras clases obtener información sobre el empleado, mientras que los métodos setNombre() y setSueldo() permiten a otras clases actualizar la información del empleado.