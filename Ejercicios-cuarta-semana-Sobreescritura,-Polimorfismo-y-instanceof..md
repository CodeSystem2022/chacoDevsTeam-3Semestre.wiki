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
#### Gutierrez, Rene Agustin - Valdez, Carlos Federico.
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
##### Atributos
La clase "Empleado" tiene dos atributos protegidos:

'nombre' de tipo 'String': representa el nombre del empleado.
'sueldo' de tipo 'double': representa el sueldo del empleado.
Estos atributos se inicializan en el constructor y se pueden acceder y modificar utilizando los métodos de acceso (getters) y establecimiento (setters).

#### Constructor
La clase "Empleado" tiene un constructor que toma dos parámetros: 'nombre' y 'sueldo'. Este constructor se utiliza para crear un objeto "Empleado" y establecer los valores iniciales de los atributos 'nombre' y 'sueldo'.
El constructor toma un parámetro 'nombre' de tipo 'String' y un parámetro 'sueldo' de tipo 'double'. Dentro del constructor, se asigna el valor del parámetro 'nombre' al atributo 'nombre' del objeto actual y se asigna el valor del parámetro 'sueldo' al atributo 'sueldo' del objeto actual.

#### Métodos
La clase "Empleado" tiene cinco métodos públicos:
Método para la sobreescritura
'obtenerDetalles()': Este método devuelve una cadena de texto que representa los detalles del empleado, incluyendo su nombre y sueldo. Este método se puede sobrescribir en clases hijas para proporcionar una representación más detallada o diferente de los detalles del empleado.
Este método devuelve una cadena de texto que combina el valor del atributo 'nombre' y el valor del atributo 'sueldo'.

Métodos de acceso (getters)
'getNombre()': Este método devuelve el valor del atributo 'nombre'. Simplemente devuelve el valor del atributo 'nombre'.
'getSueldo()': Este método devuelve el valor del atributo 'sueldo'. Simplemente devuelve el valor del atributo 'sueldo'.

Métodos de establecimiento (setters)
'setNombre()': Este método establece el valor del atributo nombre. El método toma un parámetro nombre de tipo String y establece el valor del atributo nombre del objeto actual en ese valor.
Este método toma un parámetro nombre de tipo String y establece el valor del atributo nombre del objeto actual en ese valor.

'setSueldo()': Este método establece el valor del atributo sueldo. El método toma un parámetro sueldo de tipo double y establece el valor del atributo sueldo del objeto actual en ese valor.

### Clase: Gerente.java
#### Ivan, Matias.
##### Atributos:

departamento: Un atributo de tipo String que representa el departamento en el que trabaja el gerente.

##### Constructores:
Gerente(String nombre, double sueldo, String departamento): Un constructor que recibe tres parámetros: nombre, sueldo y departamento. El constructor llama al constructor de la superclase Empleado utilizando la palabra clave super y pasa los parámetros nombre y sueldo. Luego, inicializa el atributo departamento con el valor del parámetro departamento.

##### Métodos:
obtenerDetalles(): Un método sobrescrito que devuelve un String que representa los detalles del gerente, incluyendo el nombre, sueldo y departamento. El método llama al método obtenerDetalles() de la superclase Empleado utilizando la palabra clave super y concatena el valor del atributo departamento al resultado.
getDepartamento(): Un método que devuelve el valor del atributo departamento.
setDepartamento(String departamento): Un método que establece el valor del atributo departamento con el valor del parámetro departamento.

## Paquete test
#### Clase: TestInstanceOf.java
#### Gutierrez, Hernán Alejo.
La clase TestInstanceOf tiene un método main que crea instancias de la clase Empleado y la subclase Gerente. También tiene un método llamado DeterminarTipo que toma un objeto Empleado como argumento y determina su tipo utilizando el operador instanceof.

##### Métodos:
main(String[] args): Este método es el punto de entrada de la aplicación. En este método se crean dos instancias: una de la clase Empleado y otra de la subclase Gerente. La instancia de Empleado se asigna a la variable empleado1, luego se llama al método DeterminarTipo pasando empleado1 como argumento. La instancia de Gerente se asigna a la misma variable empleado1, reemplazando la instancia anterior. Finalmente, se llama al método DeterminarTipo de nuevo, pasando empleado1 como argumento.

DeterminarTipo(Empleado empleado): Este método toma un objeto Empleado como argumento y determina su tipo utilizando el operador instanceof. Si el objeto es de tipo Gerente, se imprime "Es de tipo Gerente" y se convierte el objeto a un objeto Gerente. Luego se imprime el valor del atributo departamento del objeto Gerente. Si el objeto es de tipo Empleado, se imprime "Es de tipo Empleado". Si el objeto es de tipo Object, se imprime "Es de tipo Object".


GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVA/Leccion04
