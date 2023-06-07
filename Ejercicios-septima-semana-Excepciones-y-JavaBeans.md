<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>

# Participantes: `Juana Natalia, Gutierrez`, `Tatiana Tamara, Giménez Ríos`,`Renzo Espinola`, `Alejo Gutierrez`, `Juan Valladares`, `Matias, Ivan`, `Nicolas Balbuena`.

## `Explicacion - Aritmética: `
Este código es una clase llamada "Aritmetica" que se encuentra dentro del paquete "aritmetica". Esta clase tiene un método estático llamado "division" que recibe dos parámetros de tipo entero: "numerador" y "denominador". El propósito de este método es realizar la división del numerador entre el denominador.

El código comienza verificando si el denominador es igual a cero mediante la condición "if (denominador == 0)". Si esta condición se cumple, se lanza una excepción personalizada llamada "OperacionExcepcion" con el mensaje "Division entre cero".

Una excepción es un evento inesperado que ocurre durante la ejecución de un programa y que interrumpe el flujo normal de ejecución. En este caso, la excepción "OperacionExcepcion" se lanza cuando se intenta realizar una división entre cero, lo cual es una operación matemáticamente indefinida.

Si el denominador no es cero, el código continúa y devuelve el resultado de la división del numerador entre el denominador mediante la expresión "return numerador / denominador".

En resumen, este código define una clase "Aritmetica" con un método estático "division" que realiza una división entre dos números enteros. Si el denominador es cero, se lanza una excepción personalizada. De lo contrario, se devuelve el resultado de la división.

## `CODIGO:`
    package aritmética;

    import excepciones.OperacionExcepcion;


    public class Aritmética {

    public static int division(int numerador, int denominador){
        if(denominador == 0){
            throw new OperacionExcepcion("Division entre cero ");
        }

        return numerador / denominador;    
    }}

## `Explicacion - OperacionExcepcion:`
Este código define una clase llamada "OperacionExcepcion" en el paquete "excepciones". Esta clase hereda de la clase "RuntimeException", que es una clase de excepción en Java.

La clase "OperacionExcepcion" tiene un único constructor que recibe un parámetro de tipo String llamado "mensaje". El propósito de este constructor es crear una instancia de la excepción "OperacionExcepcion" con un mensaje específico.

Dentro del constructor, se llama al constructor de la clase padre "RuntimeException" utilizando la palabra clave "super". El constructor de la clase padre recibe el mensaje como argumento, lo cual se hace utilizando "super(mensaje)". Esto permite que la excepción "OperacionExcepcion" herede el comportamiento y las características de la clase "RuntimeException".

En resumen, este código define una clase de excepción llamada "OperacionExcepcion" que hereda de la clase "RuntimeException". La clase tiene un constructor que toma un mensaje como argumento y lo pasa al constructor de la clase padre. Esta excepción puede ser lanzada en situaciones específicas dentro de un programa para indicar un error o una operación inválida relacionada con operaciones aritméticas.

## `CODIGO:`

    package excepciones;

    public class OperacionExcepcion extends RuntimeException{
    //Constructor
    public OperacionExcepcion(String mensaje){
        super(mensaje);
    }}

## `Explicacion - TestExcepciones:`
Este código muestra un ejemplo de manejo de excepciones en Java. Veamos paso a paso cómo funciona:

El código se encuentra en el paquete "test".
Importa el método "division" de la clase "Aritmetica" del paquete "aritmetica" utilizando la declaración "import static aritmetica.Aritmetica.division".
Importa la clase "OperacionExcepcion" del paquete "excepciones".
Define una clase llamada "TestExcepciones".
El método principal "main" es el punto de entrada del programa.
Se declara una variable "resultado" de tipo entero e inicializada en 0.
Se utiliza un bloque "try-catch" para capturar excepciones.
Dentro del bloque "try", se llama al método "division(10, 0)" para realizar una división entre 10 y 0.
Si se produce una excepción del tipo "OperacionExcepcion", se captura en el bloque "catch(OperacionExcepcion e)".
En el bloque "catch(OperacionExcepcion e)", se muestra un mensaje de error indicando que ocurrió un error de tipo "OperacionExcepcion", seguido del mensaje de la excepción obtenido mediante "e.getMessage()".
Si se produce una excepción de cualquier otro tipo, se captura en el bloque "catch(Exception e)".
En el bloque "catch(Exception e)", se muestra un mensaje de error indicando que ocurrió un error general, seguido de la pila de excepciones impresa mediante "e.printStackTrace(System.out)" y el mensaje de la excepción obtenido mediante "e.getMessage()".
El bloque "finally" se ejecuta siempre, sin importar si se capturó una excepción o no. En este caso, muestra un mensaje indicando que se revisó la división entre cero.
Fuera del bloque "try-catch-finally", se imprime el valor de la variable "resultado".
El programa termina su ejecución.
En resumen, este código muestra cómo se puede capturar y manejar excepciones en Java utilizando bloques "try-catch" y "finally". Se demuestra el manejo de una excepción personalizada "OperacionExcepcion" y también se capturan excepciones generales utilizando "Exception".
## `CODIGO:`

        package test;
   
        import static aritmetica.Aritmetica.division;
        import excepciones.OperacionExcepcion;

        public class TestExcepciones {
        public static void main(String[] args) {
        int resultado = 0;
        try{
            resultado = division(10, 0);
        }catch(OperacionExcepcion e){
            System.out.println("Ocurrió un error de tipo OperacionExcepcion");
            System.out.println(e.getMessage());
        } catch(Exception e){
            System.out.println("Ocurrió un Error");
            e.printStackTrace(System.out); //Se conoce como la pila de excepciones
            System.out.println(e.getMessage());
        }
        finally{
            System.out.println("Se reviso la division entre cero");
        }
        System.out.println("La variable del resultado tiene como valor:"+resultado);
    }}  

## URL : https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVA/Leccion08