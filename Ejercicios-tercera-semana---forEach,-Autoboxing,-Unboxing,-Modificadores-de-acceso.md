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
## Modificadores de acceso público. **Gutierrez, René Agustin.**

## Modificadores de acceso de tipo protected. **Balbuena. Fernando Nicolas.**

## Modificadores de acceso de tipo default o package. **Espinola, Renzo.**

## Modificadores de acceso de tipo private. **Valladares, Juan Ignacio.**
GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVA/Leccion03
