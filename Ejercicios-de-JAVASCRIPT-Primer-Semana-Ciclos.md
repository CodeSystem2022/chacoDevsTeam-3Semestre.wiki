<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

**Index.html**

Este código representa una página web HTML que contiene un título, dos párrafos, un encabezado h2 y un pie de página. Además, se carga un archivo de script JavaScript "01-01-EjerciciosJSPrimerSemana.js" en el encabezado de la página.

En la sección head del código, se define un estilo CSS para el elemento "footer". El estilo establece que el elemento "footer" tenga posición fija en la parte inferior de la página, un fondo de color verde azulado, un ancho del 100% y una altura de 40 píxeles.

En la sección body, se encuentra el contenido de la página web. Primero, se incluye un título principal "Ejercicios de JAVASCRIPT Primer Semana Ciclos" con color verde y centrado. Luego, se agregan dos párrafos que describen brevemente los ejercicios realizados por dos autores diferentes.

Después, se crea un encabezado h2 que contiene un elemento de párrafo con el atributo id "demo". Este elemento de párrafo es donde se mostrará el resultado de los ejercicios que se ejecutan en el archivo de script JavaScript.

Finalmente, se incluye un pie de página con el autor del código "Chaco Devs Team".

En resumen, este código representa una página web simple con algunos elementos HTML y CSS básicos que sirve como contenedor para ejecutar el archivo de script JavaScript que realiza los ejercicios mencionados en los párrafos de la página.

**Script js 01-01-EjerciciosJSPrimerSemana.js**

### **1-EJERCICIO FACTORIAL-Espinola Renzo**

El primer código muestra un ejemplo de cómo se puede calcular el factorial de un número utilizando un bucle for en JavaScript. El programa comienza definiendo una variable llamada "factorial" y otra variable llamada "numero" con el valor de 4. También se define una variable "x" para almacenar el resultado.

A continuación, se realiza una verificación para asegurarse de que el valor de "numero" sea mayor que cero. Si el valor es menor que cero, se imprime un mensaje de error en la consola y se asigna el mensaje a la variable "x". Si el valor es mayor que cero, se utiliza un bucle for para calcular el factorial del número.

Dentro del bucle for, se inicializa la variable "i" con el valor de 1 y se establece una condición para que el bucle se ejecute mientras "i" sea menor o igual a "numero". En cada iteración del bucle, se multiplica el valor actual de "factorial" por "i" y se almacena el resultado en "factorial". Una vez que se ha completado el bucle for, se imprime el resultado del cálculo en la consola y se asigna a la variable "x".

### **2-EJERCICIO Determinar Neutro, positivo y negativo de una serie de numeros-Gimenez Rios Tatiana**

El segundo código muestra cómo contar la cantidad de números positivos, negativos y neutros en un array utilizando un bucle while en JavaScript. El programa comienza definiendo cinco variables: "negativo", "positivo" y "neutro" con un valor inicial de cero, y "i" y "num" que son el índice y el array, respectivamente.

A continuación, se utiliza un bucle while para recorrer cada elemento del array. Dentro del bucle, se utiliza una estructura de control if-else para comprobar si el número actual es positivo, negativo o neutro. Si el número es positivo, se incrementa la variable "positivo" en 1. Si el número es negativo, se incrementa la variable "negativo" en 1. Si el número es cero, se incrementa la variable "neutro" en 1.

Una vez que se ha recorrido todo el array, se imprime la cantidad de números positivos, negativos y neutros en la consola.

### **3-EJERCICIO Determinar múltiplos de 2 de una serie de numeros-Gutierrez Alejo**

Este ejercicio utiliza un arreglo llamado numero1 que contiene algunos números enteros. El programa utiliza un ciclo do-while para iterar sobre los elementos del arreglo y verificar si cada número es un múltiplo de 2 o no. Si es un múltiplo de 2, se imprime en la consola el mensaje "Es multiplo"; de lo contrario, se imprime el mensaje "No es multiplo". La variable contador se utiliza como contador del ciclo, y se incrementa en cada iteración hasta que se recorren todos los elementos del arreglo.

### **4-EJERCICIO Mostrar los numeros anteriores a un numero dado-Gutierrez Agustin**

Este ejercicio utiliza un ciclo while para imprimir en la consola los números enteros del 1 al valor de la variable numero2. El ciclo while ejecuta su bloque de código mientras la variable g es menor o igual al valor de numero2. En cada iteración, el programa imprime el valor de g en la consola y luego incrementa g en 1.

### **5-EJERCICIO Contador con while-Gutierrez Juana Natalia**

Este ejercicio utiliza otro ciclo while para imprimir en la consola una secuencia de números enteros del 0 al 7. El ciclo while ejecuta su bloque de código mientras la variable conteo es menor o igual a 7. En cada iteración, el programa imprime en la consola el mensaje "conteo=" concatenado con el valor de conteo, y luego incrementa conteo en 1.

### **6-EJERCICIO Contador con while-Balbuena Nicolas**
El primer bloque de código es un ciclo for que cuenta del número 1 hasta el 10. A continuación se describe cada línea de código:
_for (let i = 1; i <= 10; i++) _
Este es el inicio del ciclo for. Se inicializa la variable i con el valor de 1 y el ciclo se repetirá mientras i sea menor o igual a 10. En cada iteración, se incrementa el valor de i en 1.
_console.log(i)_
Dentro del ciclo for, se imprime en la consola el valor de i.
En resumen, este bloque de código imprimirá los números del 1 al 10 en la consola.

### **7-EJERCICIO Contador con while-Ivan Matias**

El segundo bloque de código es un ciclo while que eleva al cuadrado cada número en un array.

_let numeros = [5, 10, 15, 20]_
Se crea un array llamado numeros con los valores [5, 10, 15, 20].

_let cuadrado_
Se declara una variable cuadrado sin valor inicial.

_let i1 = 0_ Se inicializa la variable i1 con el valor de 0.

_while(i1 < numeros.length_)

Este es el inicio del ciclo while. Se repetirá mientras i1 sea menor al tamaño del array numeros.

_cuadrado = Math.pow(numeros[i1], 2)_

En cada iteración del ciclo while, se eleva al cuadrado el número del array en la posición i1 y se asigna el resultado a la variable cuadrado.

_console.log(El número ${numeros[i1]} elevado al cuadrado es: ${cuadrado})_

Dentro del ciclo while, se imprime en la consola un mensaje que indica el número del array en la posición i1 y su cuadrado.

_i1++_

n cada iteración del ciclo while, se incrementa el valor de i1 en 1.

_console.log("El programa ha finalizado por haber recorrido todos los números del array")_

Después del ciclo while, se imprime en la consola el mensaje "El programa ha finalizado por haber recorrido todos los números del array".

En resumen, este bloque de código elevará al cuadrado cada número del array numeros y luego imprimirá en la consola un mensaje que indica el número y su cuadrado. Al final, se imprimirá en la consola un mensaje indicando que el programa ha terminado de recorrer el array.

### **8-EJERCICIO Do While, Valdez Carlos Federico**

El código proporcionado es un ejemplo de un ciclo do-while en JavaScript. Este tipo de ciclo ejecuta un bloque de código al menos una vez y luego evalúa una condición para determinar si se debe seguir repitiendo el bloque.

La primera línea declara una variable llamada count e inicializa su valor en cero. Esta variable se utiliza para realizar un seguimiento del número actual de la estructura de control.

La segunda línea declara una variable llamada limite e inicializa su valor en 7. Esta variable se utiliza como la condición de finalización para la estructura de control do-while.

La estructura de control do-while se inicia en la línea 3 y se ejecuta al menos una vez. El bloque de código dentro del ciclo comienza en la línea 4 y se ejecuta una vez durante la primera iteración del ciclo. Dentro de este bloque, la variable count se incrementa en uno utilizando el operador de incremento ++. Luego, se imprime un mensaje en la consola que muestra el valor actual de count.

La última línea del ciclo do-while es una declaración de condición. La estructura de control repetirá el bloque de código dentro del ciclo siempre y cuando la variable limite sea menor que 7. En este caso, limite se inicializó con un valor de 7, por lo que la condición nunca será verdadera. Como resultado, el ciclo do-while se ejecutará solo una vez antes de salir.

En resumen, el código imprimirá un mensaje en la consola que muestra el valor actual de count una vez y luego terminará sin ejecutar el bloque de código nuevamente.

### **9-EJERCICIO FOR, Gutierrez Juan Carlos**

Este código es un pequeño programa de JavaScript que calcula la nota final de un estudiante y determina si aprobó o reprobó. A continuación, se detalla lo que hace cada parte del código:

La primera línea imprime en la consola el mensaje "Ejercicio De Juan Carlos Gutierrez" para indicar que se trata de un ejercicio realizado por alguien llamado Juan Carlos Gutiérrez.
En la segunda línea, se declara una constante llamada arregloNotasAlumno que contiene las notas del estudiante, en este caso 5, 6 y 7.
En la tercera línea, se inicializa una variable llamada notas en 0, que se utilizará para almacenar la suma de todas las notas del estudiante.
A continuación, se utiliza un bucle for para recorrer todas las notas del arreglo. En cada iteración, se suma la nota actual a la variable notas.
Después del bucle for, se divide el valor de la variable notas entre la cantidad de notas en el arreglo arregloNotasAlumno para calcular la nota final. Este valor se almacena en la variable notaFinal.
Por último, se utiliza una estructura condicional if...else para comprobar si la nota final es mayor o igual a 6. Si es así, se imprime en la consola un mensaje indicando que el estudiante aprobó y se muestra la nota final. Si no, se imprime un mensaje indicando que el estudiante reprobó y se muestra la nota final.


URL GIT: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVASCRIPT/TSLeccion01
