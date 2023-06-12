<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>

# Proyecto CalculadoraUTN

# **CLASE:**

## **CalculadoraUTN.java**

### Autores: Gimenez Rios, Tatiana Tamara - Balbuena, Fernando Nicolas - Gutierrez, ALejo H. - Gutierrez, Juana Natalia - Valladares, Juan Ignacio - Valdez, Federico

El código proporcionado es una implementación de una calculadora básica en Java utilizando la clase Scanner para leer la entrada del usuario. Te proporcionaré una documentación detallada del código.

La clase CalculadoraUTN define el comportamiento de la calculadora. A continuación, se describen las principales partes del código:

#### Método main:

Este método es el punto de entrada del programa. Aquí se inicia la ejecución del código.
Se crea una instancia de la clase Scanner llamada entrada para leer la entrada del usuario desde la consola.
El código está envuelto en un ciclo infinito while (true), lo que significa que el menú de la calculadora se mostrará repetidamente hasta que el usuario elija la opción "Salir" (opción 5) y el programa se detenga.
Dentro del ciclo, se muestra el mensaje de bienvenida y se llama al método mostrarMenu() para mostrar las opciones disponibles.
Se utiliza un bloque try-catch para capturar posibles excepciones que puedan ocurrir al leer la entrada del usuario o al realizar operaciones matemáticas.
Se lee la opción ingresada por el usuario utilizando entrada.nextLine() y se convierte a un número entero utilizando Integer.parseInt().
Se verifica si la opción ingresada está en el rango válido (1-4) para las operaciones matemáticas, y si es así, se llama al método ejecutarOperacion() pasando la opción y el objeto entrada como argumentos.
Si la opción es 5, se muestra el mensaje de despedida y se rompe el ciclo while con break.

#### Método mostrarMenu:

Este método muestra el menú de opciones de la calculadora en la consola.
Se utiliza el formato de cadena de texto de varias líneas (""") para una presentación más clara del menú.
El menú muestra las siguientes opciones: Suma, Resta, Multiplicación, División y Salir.
Después de mostrar el menú, se muestra el mensaje "Operación a realizar?" para que el usuario ingrese su elección.
Método ejecutarOperacion:

Este método recibe la opción seleccionada por el usuario y el objeto Scanner como parámetros.
Solicita al usuario que ingrese los valores de los operandos (operando1 y operando2) utilizando entrada.nextLine() y los convierte a números de punto flotante utilizando Double.parseDouble().
Dependiendo de la opción seleccionada, se realiza la operación correspondiente (suma, resta, multiplicación o división) y se muestra el resultado en la consola.
Se utiliza un bloque switch para determinar qué operación se debe ejecutar según el valor de la opción.
Si la opción no coincide con ninguna de las opciones válidas (1-4), se muestra un mensaje de error.
En resumen, este código implementa una calculadora básica que permite al usuario seleccionar una operación matemática y realizarla ingresando los operandos. El programa continuará mostrando el menú y realizando operaciones hasta que el usuario elija la opción "Salir".

GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVA/Leccion09/CalculadoraUTN