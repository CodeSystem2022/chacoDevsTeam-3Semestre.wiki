<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>

# Proyecto ConversionObjetos:
## Paquete: domain
### Clase: Empleado.java
#### Espinola, Renzo Oscar.
##### Atributos: 

protected String nombre: Almacena el nombre del empleado.
protected double sueldo: Almacena el sueldo del empleado.

#### Constructor:

public Empleado(String nombre, double sueldo): Constructor de la clase Empleado que recibe el nombre y el sueldo del empleado como parámetros y los asigna a los atributos correspondientes.

#### Métodos:

public String obtenerDetalles(): Retorna una cadena de texto que contiene los detalles del empleado, incluyendo el nombre y el sueldo.
public String getNombre(): Retorna el nombre del empleado.
public void setNombre(String nombre): Establece el nombre del empleado.
public double getSueldo(): Retorna el sueldo del empleado.
public void setSueldo(double sueldo): Establece el sueldo del empleado.
@Override public String toString(): Retorna una representación en cadena del objeto Empleado, incluyendo el nombre y el sueldo.

####Resumen:

La clase Empleado representa a un empleado y tiene los siguientes componentes:

Atributos: nombre y sueldo.
Constructor: Empleado(String nombre, double sueldo).
Métodos: obtenerDetalles(), getNombre(), setNombre(), getSueldo(), setSueldo() y toString().
La clase proporciona funcionalidad para acceder y modificar los atributos del empleado, obtener detalles y obtener una representación en cadena del objeto.

### Clase: Escritor.java
#### Gutierrez, Alejo Hernan
##### Atributos: 

final TipoEscritura tipoEscritura: Almacena el tipo de escritura del escritor. Es de tipo TipoEscritura y se declara como final, lo que significa que no se puede modificar una vez asignado.

##### Constructor:

public Escritor(String nombre, double sueldo, TipoEscritura tipoEscritura): Constructor de la clase Escritor que recibe el nombre, el sueldo y el tipo de escritura como parámetros. Utiliza super(nombre, sueldo) para llamar al constructor de la clase base Empleado y asignar el nombre y el sueldo. Luego, asigna el tipo de escritura al atributo tipoEscritura.

#### Métodos:

@Override public String obtenerDetalles(): Sobrescribe el método obtenerDetalles() de la clase base Empleado. Retorna una cadena de texto que contiene los detalles del escritor, incluyendo los detalles heredados del empleado y el tipo de escritura.

@Override public String toString(): Sobrescribe el método toString() de la clase base Empleado. Retorna una representación en cadena del objeto Escritor, incluyendo el tipo de escritura y los detalles heredados del empleado.

public TipoEscritura getTipoEscritura(): Retorna el tipo de escritura del escritor.

#### Resumen:

La clase Escritor hereda de la clase Empleado y tiene los siguientes componentes:

Atributos: tipoEscritura.
Constructor: Escritor(String nombre, double sueldo, TipoEscritura tipoEscritura).
Métodos: obtenerDetalles(), toString() y getTipoEscritura().
La clase Escritor agrega la funcionalidad para almacenar y acceder al tipo de escritura del escritor, además de aprovechar los atributos y métodos heredados de la clase Empleado.

### Clase: Gerente.java
#### Espinola, Renzo Oscar.
##### Atributos: 

private String departamento: Almacena el departamento al que pertenece el gerente.

#### Constructor:

public Gerente(String nombre, double sueldo, String departamento): Constructor de la clase Gerente que recibe el nombre, sueldo y departamento del gerente como parámetros. Utiliza super(nombre, sueldo) para llamar al constructor de la clase base Empleado y asignar el nombre y el sueldo. Luego, asigna el departamento al atributo departamento.

#### Métodos:

@Override public String obtenerDetalles(): Sobrescribe el método obtenerDetalles() de la clase base Empleado. Retorna una cadena de texto que contiene los detalles del gerente, incluyendo los detalles heredados del empleado y el departamento.

public String getDepartamento(): Retorna el departamento del gerente.

public void setDepartamento(String departamento): Establece el departamento del gerente.

#### Resumen:

La clase Gerente hereda de la clase Empleado y tiene los siguientes componentes:

Atributos: departamento.
Constructor: Gerente(String nombre, double sueldo, String departamento).
Métodos: obtenerDetalles(), getDepartamento() y setDepartamento().
La clase Gerente agrega la funcionalidad para almacenar y acceder al departamento del gerente, además de aprovechar los atributos y métodos heredados de la clase Empleado.

### Clase: TipoEscritura.java
#### Espinola, Renzo Oscar.
##### Atributos: 

private final String descripcion: Almacena la descripción del tipo de escritura.

#### Constructor:

private TipoEscritura(String descripcion): Constructor de la enumeración TipoEscritura que recibe una descripción como parámetro. Se utiliza para inicializar el atributo descripcion con el valor proporcionado al crear una constante.
Métodos:

public String getDescripcion(): Retorna la descripción del tipo de escritura.

#### Resumen:

La enumeración TipoEscritura tiene los siguientes componentes:

Atributos: descripcion.
Constructor: TipoEscritura(String descripcion).
Métodos: getDescripcion().
La enumeración TipoEscritura define constantes para representar diferentes tipos de escritura, cada una con una descripción asociada. Los métodos proporcionan la capacidad de acceder a la descripción del tipo de escritura. Esta enumeración permite representar los tipos de escritura de forma estructurada y legible en el código.

## Paquete: test
### Clase: TestConversionObjetos.java
#### Espinola, Renzo Oscar - Gutierrez, Alejo Hernan.

El código proporcionado es un ejemplo de conversión de objetos en Java. Aquí está la documentación del código:

Paquete y clases importadas:

package test: Define el paquete test al que pertenece la clase TestConversionObjetos.
import domain.*: Importa todas las clases del paquete domain, lo que incluye la clase Empleado, la clase Escritor y la enumeración TipoEscritura.
Clase TestConversionObjetos:

public class TestConversionObjetos: Define la clase TestConversionObjetos, que contiene el método main donde se realiza la conversión de objetos.
Método main:

public static void main(String[] args): Es el punto de entrada del programa. Aquí se realizan las operaciones de conversión de objetos.
Empleado empleado: Declara una variable de tipo Empleado llamada empleado.
empleado = new Escritor("Juan", 5000, TipoEscritura.CLASICO): Crea un nuevo objeto de tipo Escritor y lo asigna a la variable empleado. Esto es posible porque Escritor es una subclase de Empleado.
System.out.println(empleado.obtenerDetalles()): Imprime los detalles del empleado utilizando el método obtenerDetalles(). Aquí se demuestra el polimorfismo, ya que se ejecuta la implementación específica del método en la clase Escritor a pesar de que la variable es de tipo Empleado.
Escritor escritor = (Escritor)empleado: Realiza un "downcasting" explícito para convertir la variable empleado de tipo Empleado a tipo Escritor. Esto permite acceder a los métodos específicos de la clase Escritor, como getTipoEscritura().
escritor.getTipoEscritura(): Accede al método getTipoEscritura() de la clase Escritor a través de la variable escritor, que ahora es de tipo Escritor.
Empleado empleado2 = escritor: Realiza un "upcasting" implícito para convertir la variable escritor de tipo Escritor a tipo Empleado. Esto es seguro debido a la relación de herencia, y la variable empleado2 ahora apunta al mismo objeto que escritor.
System.out.println(empleado2.obtenerDetalles()): Imprime los detalles del empleado utilizando la variable empleado2. Nuevamente, se muestra el polimorfismo, ya que se ejecuta la implementación específica del método en la clase Escritor.
En resumen, el código realiza conversiones de objetos utilizando "downcasting" y "upcasting". Esto permite tratar un objeto de una clase derivada como un objeto de la clase base y viceversa, lo que facilita la flexibilidad y reutilización de código en aplicaciones orientadas a objetos.

# Proyecto ClaseObject:
## Paquete: domain
### Clase: Empleado.java
#### Espinola, Renzo Oscar.
##### Atributos: 

protected String nombre: Almacena el nombre del empleado.
protected double sueldo: Almacena el sueldo del empleado.

#### Constructor:

public Empleado(String nombre, double sueldo): Constructor de la clase Empleado que recibe el nombre y el sueldo del empleado como parámetros y los asigna a los atributos correspondientes.

#### Métodos:

public String obtenerDetalles(): Retorna una cadena de texto que contiene los detalles del empleado, incluyendo el nombre y el sueldo.
public String getNombre(): Retorna el nombre del empleado.
public void setNombre(String nombre): Establece el nombre del empleado.
public double getSueldo(): Retorna el sueldo del empleado.
public void setSueldo(double sueldo): Establece el sueldo del empleado.
@Override public String toString(): Retorna una representación en cadena del objeto Empleado, incluyendo el nombre y el sueldo.

####Resumen:

La clase Empleado representa a un empleado y tiene los siguientes componentes:

Atributos: nombre y sueldo.
Constructor: Empleado(String nombre, double sueldo).
Métodos: obtenerDetalles(), getNombre(), setNombre(), getSueldo(), setSueldo() y toString().
La clase proporciona funcionalidad para acceder y modificar los atributos del empleado, obtener detalles y obtener una representación en cadena del objeto.

### Clase: Escritor.java
#### Espinola, Renzo Oscar
##### Atributos: 

final TipoEscritura tipoEscritura: Almacena el tipo de escritura del escritor. Es de tipo TipoEscritura y se declara como final, lo que significa que no se puede modificar una vez asignado.

##### Constructor:

public Escritor(String nombre, double sueldo, TipoEscritura tipoEscritura): Constructor de la clase Escritor que recibe el nombre, el sueldo y el tipo de escritura como parámetros. Utiliza super(nombre, sueldo) para llamar al constructor de la clase base Empleado y asignar el nombre y el sueldo. Luego, asigna el tipo de escritura al atributo tipoEscritura.

#### Métodos:

@Override public String obtenerDetalles(): Sobrescribe el método obtenerDetalles() de la clase base Empleado. Retorna una cadena de texto que contiene los detalles del escritor, incluyendo los detalles heredados del empleado y el tipo de escritura.

@Override public String toString(): Sobrescribe el método toString() de la clase base Empleado. Retorna una representación en cadena del objeto Escritor, incluyendo el tipo de escritura y los detalles heredados del empleado.

public TipoEscritura getTipoEscritura(): Retorna el tipo de escritura del escritor.

#### Resumen:

La clase Escritor hereda de la clase Empleado y tiene los siguientes componentes:

Atributos: tipoEscritura.
Constructor: Escritor(String nombre, double sueldo, TipoEscritura tipoEscritura).
Métodos: obtenerDetalles(), toString() y getTipoEscritura().
La clase Escritor agrega la funcionalidad para almacenar y acceder al tipo de escritura del escritor, además de aprovechar los atributos y métodos heredados de la clase Empleado.

### Clase: Gerente.java
#### Espinola, Renzo Oscar.
##### Atributos: 

private String departamento: Almacena el departamento al que pertenece el gerente.

#### Constructor:

public Gerente(String nombre, double sueldo, String departamento): Constructor de la clase Gerente que recibe el nombre, sueldo y departamento del gerente como parámetros. Utiliza super(nombre, sueldo) para llamar al constructor de la clase base Empleado y asignar el nombre y el sueldo. Luego, asigna el departamento al atributo departamento.

#### Métodos:

@Override public String obtenerDetalles(): Sobrescribe el método obtenerDetalles() de la clase base Empleado. Retorna una cadena de texto que contiene los detalles del gerente, incluyendo los detalles heredados del empleado y el departamento.

public String getDepartamento(): Retorna el departamento del gerente.

public void setDepartamento(String departamento): Establece el departamento del gerente.

#### Resumen:

La clase Gerente hereda de la clase Empleado y tiene los siguientes componentes:

Atributos: departamento.
Constructor: Gerente(String nombre, double sueldo, String departamento).
Métodos: obtenerDetalles(), getDepartamento() y setDepartamento().
La clase Gerente agrega la funcionalidad para almacenar y acceder al departamento del gerente, además de aprovechar los atributos y métodos heredados de la clase Empleado.

### Clase: TipoEscritura.java
#### Espinola, Renzo Oscar.
##### Atributos: 

private final String descripcion: Almacena la descripción del tipo de escritura.

#### Constructor:

private TipoEscritura(String descripcion): Constructor de la enumeración TipoEscritura que recibe una descripción como parámetro. Se utiliza para inicializar el atributo descripcion con el valor proporcionado al crear una constante.
Métodos:

public String getDescripcion(): Retorna la descripción del tipo de escritura.

#### Resumen:

La enumeración TipoEscritura tiene los siguientes componentes:

Atributos: descripcion.
Constructor: TipoEscritura(String descripcion).
Métodos: getDescripcion().
La enumeración TipoEscritura define constantes para representar diferentes tipos de escritura, cada una con una descripción asociada. Los métodos proporcionan la capacidad de acceder a la descripción del tipo de escritura. Esta enumeración permite representar los tipos de escritura de forma estructurada y legible en el código.

## Paquete: test
### Clase: TestClaseObject.java
#### Gutierrez, Juana Natalia.

El código proporcionado es un ejemplo de uso de métodos de la clase Object en Java. Aquí está la documentación del código:

Paquete y clases importadas:

package test: Define el paquete test al que pertenece la clase TestClaseObject.
import domain.*: Importa todas las clases del paquete domain, lo que incluye la clase Empleado.
Clase TestClaseObject:

public class TestClaseObject: Define la clase TestClaseObject, que contiene el método main donde se realizan las pruebas de los métodos de la clase Object.
Método main:

public static void main(String[] args): Es el punto de entrada del programa. Aquí se realizan las pruebas de los métodos de la clase Object.

Empleado empleado1 = new Empleado("Juan", 5000): Crea un objeto de tipo Empleado llamado empleado1 con el nombre "Juan" y un sueldo de 5000.

Empleado empleado2 = new Empleado("Juan", 5000): Crea otro objeto de tipo Empleado llamado empleado2 con los mismos valores que empleado1.

if(empleado1 == empleado2): Compara las referencias de los objetos empleado1 y empleado2 utilizando el operador ==. Si las referencias son iguales, imprime "Tienen la misma referencia en memoria"; de lo contrario, imprime "Tienen distinta referencia en memoria". Esta comparación verifica si los objetos apuntan a la misma ubicación en memoria.

if(empleado1.equals(empleado2)): Compara el contenido de los objetos empleado1 y empleado2 utilizando el método equals(). Si el contenido es igual, imprime "Los objetos son iguales en contenido"; de lo contrario, imprime "Los objetos son distintos en contenido". Esta comparación verifica si los objetos tienen los mismos valores en sus atributos.

if(empleado1.hashCode() == empleado2.hashCode()): Compara los valores de hash de los objetos empleado1 y empleado2 utilizando el método hashCode(). Si los valores de hash son iguales, imprime "El valor hashCode es igual"; de lo contrario, imprime "El valor hashCode es diferente". El valor de hash es una representación numérica del objeto y se utiliza en algunas operaciones de búsqueda y comparación.

En resumen, el código muestra cómo utilizar los métodos equals(), hashCode() y el operador == para comparar objetos en Java. Estos métodos y operadores se heredan de la clase Object, que es la clase base de todas las clases en Java. Los métodos equals() y hashCode() son utilizados para comparar el contenido y obtener un valor de hash de un objeto, respectivamente, mientras que el operador == se utiliza para comparar las referencias de los objetos.

# Proyecto ClasesAbstractas:
## Paquete: domain
### Clase: FiguraGeometrica.java
#### Gutierrez, Rene Agustin.
#### Atributos:

protected String tipoFigura: Es un atributo protegido que representa el tipo de figura geométrica. Está disponible para las subclases de FiguraGeometrica.

#### Constructor:

protected FiguraGeometrica(String tipoFigura): Es un constructor protegido que recibe como parámetro el tipo de figura geométrica y lo asigna al atributo tipoFigura.

#### Método abstracto:

public abstract void dibujar(): Es un método abstracto que no tiene implementación en la clase FiguraGeometrica. Las subclases de FiguraGeometrica deben proporcionar una implementación concreta para este método.
Métodos getter y setter:

public String getTipoFigura(): Es un método público que devuelve el valor del atributo tipoFigura.
public void setTipoFigura(String tipoFigura): Es un método público que establece el valor del atributo tipoFigura utilizando el valor pasado como argumento.
Método toString():

@Override public String toString(): Es un método anulado de la clase Object que devuelve una representación de cadena de la instancia de FiguraGeometrica. La representación de cadena incluye el valor del atributo tipoFigura.
En resumen, la clase FiguraGeometrica es una clase abstracta que proporciona una estructura básica para representar figuras geométricas. Define un atributo protegido, un constructor para inicializar el atributo, un método abstracto para dibujar la figura y métodos getter y setter para acceder al atributo. Las subclases de FiguraGeometrica deben proporcionar una implementación para el método dibujar().

### Clase: FiguraGeometrica.java
#### Valdez, Federico.
#### Paquete y clase:

package domain: Define el paquete domain al que pertenece la clase Rectangulo.
public class Rectangulo extends FiguraGeometrica: Define la clase Rectangulo que extiende la clase FiguraGeometrica, lo que significa que Rectangulo es una subclase de FiguraGeometrica.

#### Constructor:

public Rectangulo(String tipoFigura): Es un constructor público de la clase Rectangulo que recibe como parámetro el tipo de figura geométrica y lo pasa al constructor de la clase base FiguraGeometrica utilizando super(tipoFigura). Esto permite inicializar el atributo tipoFigura de la clase base.

Método dibujar():

@Override public void dibujar(): Es un método anulado de la clase FiguraGeometrica que implementa la forma de dibujar un rectángulo. En este caso, simplemente imprime "Se imprime un: " seguido del nombre de la clase actual obtenido mediante this.getClass().getSimpleName().
En resumen, la clase Rectangulo es una subclase de FiguraGeometrica que hereda su atributo tipoFigura y su método dibujar(). La clase Rectangulo proporciona su propia implementación para el método dibujar(), que imprime un mensaje indicando que se está imprimiendo un rectángulo. Al crear un objeto Rectangulo, se debe proporcionar el tipo de figura geométrica en el constructor, que se pasa a la clase base para su inicialización.

## Paquete: test
### Clase: TestAbstractas.java
#### Valdez, Federico.

Paquete y clase:

package test: Define el paquete test al que pertenece la clase testAbstractas.
public class testAbstractas: Define la clase testAbstractas.
Importación de clases:

import domain.*: Importa todas las clases del paquete domain, lo que incluye la clase FiguraGeometrica y la clase Rectangulo.
Método main:

public static void main(String[] args): Es el método principal que se ejecuta cuando se inicia la aplicación.
FiguraGeometrica figura = new Rectangulo("Rectangulo"): Crea un objeto de tipo Rectangulo y lo asigna a una variable de tipo FiguraGeometrica. Utiliza el constructor de la clase Rectangulo pasando el argumento "Rectangulo" como tipo de figura.
figura.dibujar(): Llama al método dibujar() del objeto figura, que imprimirá un mensaje específico para el tipo de figura geométrica.
En resumen, la clase testAbstractas crea un objeto de tipo Rectangulo y lo trata como un objeto de tipo FiguraGeometrica. Esto demuestra el concepto de polimorfismo, donde un objeto de una clase derivada (Rectangulo) se puede tratar como un objeto de una clase base (FiguraGeometrica). El método dibujar() de la clase Rectangulo se ejecutará debido a la implementación del polimorfismo, y se imprimirá un mensaje específico para el rectángulo.

GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVA/Leccion05
