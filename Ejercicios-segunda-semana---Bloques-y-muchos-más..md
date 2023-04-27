<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>

# **PROYECTO ARGUMENTOS VARIABLES**.
## Clase TestArgumentosVariables.java **(Espinola, Renzo)**
La clase TestArgumentosVariables contiene un método principal main, que es el punto de entrada de la aplicación. Este método llama a dos métodos, imprimirNumeros y variosParametros, ambos definidos en la misma clase.

El método imprimirNumeros acepta una cantidad variable de argumentos de tipo entero. La sintaxis int ...numeros indica que el método puede recibir uno o varios argumentos de tipo int. Internamente, los argumentos se tratan como un arreglo de enteros denominado numeros. El método recorre el arreglo con un bucle for y muestra cada uno de los elementos.

El método variosParametros acepta tres argumentos: nombre, apellido y una cantidad variable de números enteros. La sintaxis int ...numeros en este caso indica que el método puede recibir uno o varios números enteros, y se espera que este parámetro sea el último en la lista de argumentos. El método muestra el nombre y apellido proporcionados y luego llama al método imprimirNumeros con los argumentos numeros, que se tratan como un arreglo de enteros.

En el método main, se llaman a los métodos imprimirNumeros y variosParametros con diferentes conjuntos de argumentos. En el primer caso, se pasan los valores 3, 4 y 5. En el segundo caso, se pasan los valores 1 y 2. En el tercer caso, se pasan los valores "Juan", "Perez", 7, 8 y 9. La salida de la aplicación muestra los argumentos que se proporcionaron y los valores que se imprimieron con el método imprimirNumeros.

Este ejemplo ilustra cómo se pueden usar argumentos variables en Java para crear métodos que acepten diferentes cantidades de argumentos de un determinado tipo sin tener que definir una cantidad fija de parámetros en la firma del método.

# **PROYECTO ENUMERACIONES**.
## Clase Continentes.java **(Ivan, Matias.)**
La enumeración Continentes define cinco constantes: AFRICA, EUROPA, ASIA, AMERICA y OCEANIA. Cada constante representa un continente y se inicializa con dos valores: la cantidad de países que pertenecen al continente y la cantidad de habitantes que viven en el continente. Por ejemplo, la constante AFRICA se inicializa con un valor de 53 para la cantidad de países y "1.2 billones" para la cantidad de habitantes.

La enumeración Continentes tiene dos campos privados: paises y habitantes. Estos campos se utilizan para almacenar la cantidad de países y la cantidad de habitantes para cada continente.

La enumeración Continentes tiene un constructor privado que acepta dos argumentos: paises y habitantes. Este constructor se utiliza para inicializar los campos paises y habitantes para cada constante de la enumeración.

La enumeración Continentes también tiene dos métodos públicos getPaises y getHabitantes. Estos métodos se utilizan para recuperar los valores encapsulados en cada constante de la enumeración. El método getPaises devuelve el valor del campo paises y el método getHabitantes devuelve el valor del campo habitantes.

En resumen, esta enumeración se utiliza para representar los continentes y proporcionar información sobre la cantidad de países y la cantidad de habitantes en cada continente. Los campos privados y el constructor privado se utilizan para encapsular los valores, mientras que los métodos públicos se utilizan para acceder a ellos.

## Clase Dias.java **(Valladares, Juan Ignacio.)**
La enumeración Dias define siete constantes: LUNES, MARTES, MIERCOLES, JUEVES, VIERNES, SABADO y DOMINGO. Cada constante representa un día de la semana.

Las constantes de la enumeración son implícitamente públicas, estáticas y finales, lo que significa que no se pueden modificar después de la inicialización. Además, no es necesario definir constructores para las constantes, ya que se crean automáticamente.

Esta enumeración se puede utilizar para representar los días de la semana en un programa Java. Por ejemplo, se puede utilizar para verificar si un día determinado es un día laborable o un día no laborable.

En resumen, esta enumeración es una forma conveniente de representar un conjunto fijo de valores en Java. Las constantes son públicas, estáticas y finales, lo que significa que se pueden acceder desde cualquier lugar del código y no se pueden modificar. Además, las constantes no necesitan ser instanciadas, lo que hace que el código sea más fácil de leer y mantener.

## Clase TestEnumeraciones.java (**Balbuena, Fernando Nicolas - Ivan, Matias - Valladares, Juan Ignacio.**)
El código es un ejemplo de cómo utilizar las enumeraciones en Java. En este caso, se importan dos enumeraciones: "Continentes" y "Dias". Luego, en el método "main", se realizan varias llamadas a los métodos y se imprimen los resultados en la consola.

En particular, se utilizan los valores de la enumeración "Continentes" para imprimir información sobre los continentes, como el número de países y habitantes. Se accede a estos valores a través de los métodos "getPaises" y "getHabitantes", que se definen en la propia enumeración.

También se utiliza la enumeración "Dias" para llamar al método "indicarDiaSemana", que recibe como parámetro un valor de la enumeración "Dias" y utiliza una estructura switch para imprimir un mensaje dependiendo del día de la semana.

En general, las enumeraciones son útiles para definir un conjunto de valores fijos y limitados, que se pueden utilizar en todo el código y que facilitan la lectura y comprensión del mismo.

# Proyecto Bloque de Inicialización
## Clase Persona.java (**Valdez, Federico - Gutierrez, Juana Natalia.**)
La clase Persona define objetos que representan a una persona y tiene los siguientes elementos:
### Atributos
idPersona : atributo de instancia de tipo int que es final (su valor no puede ser cambiado) y privado (solo se puede acceder a él a través de los métodos públicos de la clase). Al ser un atributo de instancia, cada objeto Persona tendrá su propio valor para este atributo.
contadorPersonas: atributo de clase de tipo int que es estático (perteneciente a la clase en lugar de a un objeto específico) y privado (solo se puede acceder a él a través de los métodos públicos de la clase). Se utiliza para llevar la cuenta del número de objetos Persona que se han creado.

### Métodos
static{} : bloque de inicialización estático que se ejecuta una vez cuando se carga la clase en memoria. En este bloque, se incrementa el valor de contadorPersonas en 1.
{} : bloque de inicialización no estático o de instancia que se ejecuta cada vez que se crea un objeto Persona. En este bloque, se asigna al atributo idPersona el valor actual de contadorPersonas y luego se incrementa contadorPersonas en 1.
Persona() : constructor público sin argumentos que se utiliza para crear objetos Persona. No realiza ninguna acción adicional, aparte de imprimir un mensaje a la consola indicando que se ha creado un objeto.
getIdPersona(): método público que devuelve el valor actual del atributo idPersona.
toString() : método público que devuelve una cadena de caracteres que representa al objeto Persona. En este caso, simplemente devuelve una cadena que indica el valor del atributo idPersona.

La clase Persona utiliza bloques de inicialización estáticos y no estáticos para realizar tareas adicionales cada vez que se crea un objeto de esta clase. Los bloques de inicialización no estáticos se ejecutan antes del constructor de la clase y se utilizan para realizar tareas que deben realizarse antes de que se cree el objeto. Los bloques de inicialización estáticos, por otro lado, se ejecutan solo una vez cuando se carga la clase en memoria y se utilizan para realizar tareas que solo deben realizarse una vez, como la inicialización de atributos estáticos o la carga de bibliotecas externas.

## Clase TestBloqueInicializacion.java (Gutierrez, Juana Natalia.)
El siguiente código se encuentra en el paquete "test" y tiene una clase llamada "TestBloqueInicializacion".

La clase importa la clase "Persona" del paquete "domain" mediante la sentencia de importación "import domain.Persona;".

La clase tiene un método estático llamado "main" que es el punto de entrada del programa. El método crea dos objetos de la clase "Persona" llamados "persona1" y "persona2" mediante la sentencia "Persona persona1 = new Persona();" y "Persona persona2 = new Persona();", respectivamente.

Después de crear los objetos, se imprime el valor de cada uno de ellos mediante las sentencias "System.out.println("persona1 = " + persona1);" y "System.out.println("persona2 = "+ persona2);".

En resumen, este programa crea dos objetos de la clase "Persona" y muestra su valor por consola.

URL GIT: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/wiki/Ejercicios-segunda-semana---Bloques-y-muchos-m%C3%A1s.