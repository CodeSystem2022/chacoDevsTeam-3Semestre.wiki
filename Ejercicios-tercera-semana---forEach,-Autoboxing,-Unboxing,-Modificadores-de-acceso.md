<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>

# Manejo del ForEach.
## **Ivan, Matias.**
### **Paquete domain**
#### Clase: Persona
##### Atributos:
 
**1. nombre**: variable de tipo String que almacena el nombre de la persona. Es de acceso privado (private).

##### **Constructor**:

**1. Persona(String nombre)**: constructor que recibe un parámetro nombre de tipo String y lo asigna al atributo nombre.

##### **Métodos**:

**1. getNombre()**: método de acceso que devuelve el valor del atributo nombre.

**2. setNombre(String nombre)**: método modificador que asigna un valor al atributo nombre.

**3. toString()**: método sobrescrito de la clase Object que devuelve una cadena de caracteres que representa el estado actual del objeto Persona. La cadena contiene el valor del atributo nombre.

### **Paquete test**
#### **Clase TestForEach**

##### **Atributos**:
No tiene atributos propios.

##### **Constructor**:
No tiene un constructor propio, pero utiliza un constructor de la clase Persona para crear objetos de ese tipo y almacenarlos en el arreglo personas[].

##### **Métodos**:
**1. public static void main(String[] args)**: Es el método principal que se ejecuta al correr el programa. En él se definen dos arreglos, edades[] y personas[], y se utiliza un bucle ForEach para recorrerlos e imprimir su contenido. En el caso del arreglo de objetos personas[], se utiliza el método toString() de la clase Persona para imprimir información detallada de cada objeto.


# Autoboxing y Unboxing
## **Gutierrez, Juan Carlos.**
### **Paquete test**
#### **Clase TestAutoboxinUnboxing**

Este código muestra cómo funcionan las clases envolventes o "Wrappers" en Java, las cuales son clases que encapsulan a los tipos primitivos para permitir su uso como objetos.

En el código se muestra la definición de una variable enteroPrim de tipo int (tipo primitivo) y una variable entero de tipo Integer (clase envolvente del tipo int). Luego se muestra cómo se puede utilizar el método doubleValue() de la clase Integer para convertir el valor encapsulado en entero a un tipo double mediante auto-boxing.

También se muestra cómo se puede realizar un unboxing, es decir, convertir una variable de tipo Integer a un tipo primitivo int. Esto se hace mediante la asignación de la variable entero a una variable de tipo int llamada entero2.

En resumen, este código muestra cómo se pueden utilizar las clases envolventes para trabajar con tipos primitivos como objetos en Java, lo que permite realizar operaciones y manipulaciones adicionales que no están disponibles para los tipos primitivos.

# Modificadores de acceso.
## **Paquete: paquete1**
### **Clase: Clase1**
#### **Gutierrez, Rene Agustin-Balbuena, Fernando Nicolas**

##### **Atributos**:
**1. atributoPublic**: atributo de acceso público de tipo String.

**2. atributoProtected**: atributo de acceso protegido de tipo String.

##### **Constructores**:
**1. Clase1()**: constructor público que imprime un mensaje por consola.

**2.Clase1(String atributoPublic)**: constructor protegido que imprime un mensaje por consola.

##### **Métodos**:
**1. metodoPublico()**: método de acceso público que imprime un mensaje por consola.

**2. metodoProtected()**: método de acceso protegido que imprime un mensaje por consola.

### **Clase: Clase2**
#### **Espinola, Renzo**

La clase Clase2 es una clase pública que pertenece al paquete paquete1. Esta clase tiene un atributo de acceso por defecto llamado atributoDefault, un constructor público y un método de acceso por defecto llamado metodoDefault.

##### **Atributos**:

**1. atributoDefault**: Es un atributo de acceso por defecto de tipo String que tiene un valor inicial "Valor del atributo default".

##### **Constructor**:

**1. Clase2()**: Es un constructor público de la clase Clase2. Este constructor inicializa el atributo atributoDefault con el valor "Modificacion del atributo default". También llama al constructor de la superclase Object. Finalmente, llama al método metodoDefault().

##### **Métodos**:

**1. metodoDefault()**: Es un método de acceso por defecto de la clase Clase2. Este método imprime un mensaje "Metodo default" en la consola.

### **Clase: ClaseHija2**

#### **Espinola, Renzo**

La clase ClaseHija2 es una subclase de Clase2 que extiende su comportamiento y hereda sus atributos y métodos.

La clase ClaseHija2 tiene un constructor público sin argumentos que llama al constructor sin argumentos de su superclase Clase2 utilizando la palabra clave super(). Luego, modifica el valor del atributo atributoDefault y llama al método metodoDefault().

No tiene ningún otro atributo o método propio, por lo que hereda los atributos y métodos de su superclase Clase2.

### **Clase: TestDefault**

#### **Valladares, Juan Ignacio-Espinola, Renzo**

El código presentado se encarga de realizar pruebas sobre los atributos y métodos de las clases definidas en los paquetes paquete1 y paquete2. A continuación, se presenta la documentación del código separada por secciones:

Importaciones
En el código se realiza la importación de la clase Clase4 del paquete paquete2. Para ello, se utiliza la sentencia import paquete2.Clase4;. La finalidad de esta importación es poder utilizar la clase Clase4 en el método main de la clase TestDefault.

Clase TestDefault
La clase TestDefault es la clase principal del programa y cuenta con el método main que es el punto de entrada del programa. En este método se realizan las pruebas de los atributos y métodos de las clases ClaseHija2 y Clase4.

Pruebas con la ClaseHija2
Dentro del método main de la clase TestDefault se crea una instancia de la clase ClaseHija2 utilizando la sentencia ClaseHija2 claseH2 = new ClaseHija2();. A continuación, se modifica el valor del atributo atributoDefault de la clase ClaseHija2 con la sentencia claseH2.atributoDefault = "Cambio dessde la prueba"; y se imprime el nuevo valor con la sentencia System.out.println("claseH2 atributo default = " + claseH2.atributoDefault);.

Pruebas con la Clase4
También dentro del método main de la clase TestDefault se crea una instancia de la clase Clase4 utilizando la sentencia Clase4 clase4 = new Clase4("Publico");. A continuación, se imprime el valor del atributo privado atributoPrivate de la clase Clase4 con la sentencia System.out.println(clase4.getAtributoPrivate());. Luego, se modifica el valor del atributo privado atributoPrivate de la clase Clase4 con la sentencia clase4.setAtributoPrivate("Cambio"); y se vuelve a imprimir el valor actualizado del atributo con la sentencia System.out.println("clase4 = " + clase4.getAtributoPrivate());.

En resumen, el código se encarga de realizar pruebas de los atributos y métodos de las clases ClaseHija2 y Clase4

## **Paquete: paquete2**
### **Clase: Clase3**
#### **Balbuena, Fernando Nicolas**

La clase Clase3 se encuentra en el paquete paquete2 y extiende la clase Clase1 del paquete paquete1. La clase Clase3 tiene un constructor público sin parámetros que llama al constructor protegido de la clase Clase1 y modifica el valor del atributo protegido atributoProtected de Clase1.

##### **Atributos**:

**1. atributoPublic**: atributo público de tipo String heredado de Clase1 y modificado en el constructor de Clase3.
**2. atributoProtected**: atributo protegido de tipo String heredado de Clase1 y modificado en el constructor de Clase3.

##### **Constructor**:

**1. public Clase3()**: constructor público de la clase Clase3 que llama al constructor protegido de Clase1 pasando el argumento "protected", modifica el valor del atributo protegido atributoProtected de Clase1 e imprime el valor del mismo.

##### **Métodos**: no tiene ningún método adicional.

### **Clase: Clase4**
#### **Valladares, Juan Ignacio**

##### **Atributos**:

**1. atributoPrivate**: un atributo de tipo String que es privado y solo puede ser accedido mediante los métodos de la clase.

##### **Constructores**:

**1. Clase4()**: un constructor privado sin argumentos que imprime un mensaje por consola. Este constructor se llama dentro del constructor público Clase4(String argumento).

**2. Clase4(String argumento)**: un constructor público que recibe un argumento de tipo String. Este constructor llama al constructor privado Clase4() e imprime un mensaje por consola.

##### **Métodos**:

**1. metodoPrivado()**: un método privado que no recibe argumentos y no devuelve ningún valor. Este método imprime un mensaje por consola.

**2. getAtributoPrivate()**: un método público que no recibe argumentos y devuelve el valor del atributo privado atributoPrivate.

**3. setAtributoPrivate(String atributoPrivate)**: un método público que recibe un argumento de tipo String y establece el valor del atributo privado atributoPrivate con el valor del argumento.

## **Paquete: test**
### **Clase: TestModificadoresAcceso**
#### **Gutierrez, Rene Agustin-Balbuena, Fernando Nicolas**

La clase TestModificadoresAcceso se encarga de crear objetos de las clases Clase1 y Clase3, ambas pertenecientes a paquetes distintos (paquete1 y paquete2, respectivamente), para probar el acceso a sus miembros de diferentes modificadores de acceso.

La clase TestModificadoresAcceso tiene un único método main, que es el punto de entrada del programa. Dentro de este método, se realizan las siguientes acciones:

1-Se crea un objeto de la clase Clase1 llamado clase1 mediante la instrucción Clase1 clase1 = new Clase1();.

2-Se muestra por consola el valor del atributo público de clase1 mediante la instrucción System.out.println("clase1 = " + clase1.atributoPublic);.

3-Se llama al método público de clase1 mediante la instrucción clase1.metodoPublico();.

4-Se crea un objeto de la clase Clase3 llamado claseHija mediante la instrucción Clase3 claseHija = new Clase3();.

5-Se muestra por consola la dirección de memoria de claseHija mediante la instrucción System.out.println("claseHija = " + claseHija);.

En resumen, este programa crea objetos de diferentes clases y accede a sus miembros de diferentes modificadores de acceso para comprobar su correcto funcionamiento.


GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVA/Leccion03
