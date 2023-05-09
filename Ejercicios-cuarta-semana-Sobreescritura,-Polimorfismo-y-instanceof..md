<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>

# Proyecto Sobreescritura y Polimorfismo:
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

##  Paquete: test
### Clase: TestSobreescritura.java
#### Valdez, Carlos Federico.
##### Descripción general:

El código es una clase de prueba (TestSobreescritura) que contiene un método main(). En el método main() se crean dos objetos Empleado (uno de la clase Empleado y otro de la clase Gerente) y se llama al método imprimir() para imprimir los detalles de cada objeto.

##### Métodos:

main(String[] args): método principal de la clase TestSobreescritura. Este método crea dos objetos Empleado (uno de la clase Empleado y otro de la clase Gerente) y llama al método imprimir() para imprimir los detalles de cada objeto.

imprimir(Empleado empleado): método estático que toma un objeto Empleado como argumento y lo imprime en la consola. Este método llama al método obtenerDetalles() del objeto Empleado para obtener los detalles y los imprime en la consola.

##### Comportamiento:

En el método main(), se crea un objeto Empleado (empleado1) de la clase Empleado con nombre "Juan" y sueldo de 10000. Luego, se llama al método imprimir() con el objeto empleado1 como argumento. El método imprimir() imprime los detalles del objeto empleado1 en la consola, que incluyen el nombre "Juan" y el sueldo de 10000.

A continuación, se crea un objeto Gerente (gerente1) de la clase Gerente con nombre "Jose", sueldo de 5000 y departamento "Sistemas". El objeto gerente1 se asigna a la variable empleado1 (de tipo Empleado). Luego, se llama al método imprimir() con el objeto empleado1 como argumento. Como empleado1 se ha reasignado con el objeto gerente1, el método imprimir() imprime los detalles del objeto gerente1 en la consola, que incluyen el nombre "Jose", el sueldo de 5000 y el departamento "Sistemas".

En resumen, el código prueba la funcionalidad de la sobreescritura de métodos. La clase Gerente sobrescribe el método obtenerDetalles() de la clase Empleado para agregar información adicional sobre el departamento. Al llamar al método obtenerDetalles() en el objeto gerente1, se llama a la versión sobreescrita del método en la clase Gerente, y se imprime información adicional sobre el departamento en la consola.

# Proyecto InstanceOf:
## Paquete: domain
### Clase: Empleado.java
#### Gutierrez, Juan Carlos.
##### Descripción general:

Este es un código Java para la clase "Empleado", que representa a un empleado. La clase tiene dos variables de instancia, "nombre" (nombre) y "sueldo" (salario), y un constructor que inicializa estas variables.

La clase también tiene métodos getter y setter para ambas variables de instancia. El método "getNombre()" devuelve el nombre del empleado, mientras que el método "setNombre(String nombre)" establece el nombre del empleado en el valor dado. De manera similar, el método "getSueldo()" devuelve el salario del empleado, mientras que el método "setSueldo(double sueldo)" establece el salario del empleado en el valor dado.

La clase también tiene un método "obtenerDetalles()" (getDetails) que devuelve una representación de cadena del nombre y salario del empleado. Este método se puede anular en las subclases para proporcionar una implementación más específica.

En general, esta clase proporciona una representación básica de un empleado con un nombre y un salario y permite la personalización a través de subclases y anulaciones de métodos.

### Clase: Gerente.java
#### Ivan, Matias.
##### Descripción general:

La clase "Gerente" hereda los atributos y métodos de la clase "Empleado" y añade un atributo "departamento" específico de la clase "Gerente" y un método "obtenerDetalles()" que devuelve los detalles del gerente con información adicional sobre su departamento.

## Paquete test
#### Clase: TestInstanceOf.java
#### Gutierrez, Hernán Alejo.






GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVA/Leccion04
