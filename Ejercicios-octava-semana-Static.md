<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>



# Tatiana Tamara, Giménez Rios - Video 1 y 2
###

Explicando Paso a Paso Video 1

1. Se define un método estático llamado "saludar". Este método no recibe ningún parámetro. Al ser estático, pertenece a la clase Persona y no a las instancias individuales de la clase. El método simplemente imprime en la consola el mensaje "Saludos desde este método static".

2. Se define otro método estático llamado "saludar2" que recibe un parámetro llamado "persona". Este método imprime en la consola el nombre y apellido de la persona pasada como argumento, concatenándolos con un espacio en blanco.

3. Se crea una instancia de la clase Persona llamada "persona1" utilizando el constructor y se le pasan los valores "Martin" y "Perez" como parámetros.

4. Se muestra en la consola el valor del atributo "apellido" de "persona1" utilizando la sintaxis "persona1.apellido".

5. Se muestra en la consola el objeto "persona1" en sí, lo que imprimirá el estado actual de la instancia "persona1" de la clase Persona.

6. Se crea otra instancia de la clase Persona llamada "persona2" utilizando el constructor y se le pasan los mismos valores "Martin" y "Perez" como parámetros.

7. Se muestra en la consola el valor del atributo "apellido" de "persona2" utilizando la sintaxis "persona2.apellido".

8. Se muestra en la consola el objeto "persona2" en sí, lo que imprimirá el estado actual de la instancia "persona2" de la clase Persona.

En resumen, este código define dos métodos estáticos en la clase Persona, que pueden ser llamados directamente desde la clase sin la necesidad de crear instancias. Luego, se crean instancias de la clase Persona utilizando el constructor y se utilizan para mostrar valores en la consola.

# `Codigo:`
    static saludar(){
           console.log('Saludos desde este método static');   
       }

      static saludar2(persona){
           console.log(persona.nombre+' '+persona.apellido);
      }
      }

    let persona1 =new Persona('Martin', 'Perez');
    console.log(persona1.apellido);
    console.log(persona1);
    let persona2 =new Persona('Martin', 'Perez');
    console.log(persona2.apellido)
    console.log(persona2);

Explicando Paso a Paso Video 2


1. Se llama al método estático "saludar" de la clase "Empleado" utilizando la sintaxis "Empleado.saludar()". Esto imprimirá en la consola el mensaje "Saludos desde este método static" que se define en el método estático "saludar".

2. Se llama al método estático "saludar2" de la clase "Empleado" utilizando la sintaxis "Empleado.saludar2(empleado1)". El parámetro "empleado1" es un objeto de la clase "Empleado". El método "saludar2" imprime en la consola el nombre y apellido de la persona pasada como argumento, en este caso, "Maria Gimenez", que son los valores del objeto "empleado1".

3. Se muestra en la consola el valor de la variable estática "contadorPersona" de la clase "Persona" utilizando la sintaxis "console.log(Persona.contadorPersona)". Esto mostrará el valor actual de la variable "contadorPersona" de la clase "Persona".

4. Se muestra en la consola el valor de la variable estática "contadorPersona" de la clase "Empleado" utilizando la sintaxis "console.log(Empleado.contadorPersona)". Esto mostrará el valor actual de la variable "contadorPersona" de la clase "Empleado".

5. Se intenta mostrar en la consola el valor del atributo "email" del objeto "persona1" utilizando la sintaxis "console.log(persona1.email)". Sin embargo, este código está comentado en el código original, por lo que esta línea de código no se ejecutará y no se mostrará ningún valor.

6. Se intenta mostrar en la consola el valor del atributo "email" del objeto "empleado1" utilizando la sintaxis "console.log(empleado1.email)". De manera similar al punto anterior, esta línea de código también está comentada en el código original y no se ejecutará.

En resumen, este código llama a los métodos estáticos "saludar" y "saludar2" de la clase "Empleado", muestra los valores de las variables estáticas "contadorPersona" de las clases "Persona" y "Empleado", y intenta mostrar los valores de los atributos "email" de los objetos "persona1" y "empleado1" (aunque estas líneas están comentadas en el código original y no se ejecutan).

# `Codigo:`
    Empleado.saludar();
    Empleado.saludar2(empleado1);

    //console.log(persona1.contadorObjetosPersona)
    console.log(Persona.contadorPersona);
    console.log(Empleado.contadorPersona);

    console.log(persona1.email);
    console.log(empleado1.email);

# Valdez, Carlos Federico - Video 3
###

Explicando Paso a Paso

La línea de código "static contadorPersona = 0;" declara una variable estática llamada "contadorPersona" en la clase. 

Aquí tienes una explicación paso a paso de lo que hace esta línea de código:

1. La palabra clave "static" indica que la variable pertenece a la clase en sí misma en lugar de a las instancias individuales de la clase. Esto significa que la variable "contadorPersona" se compartirá entre todas las instancias de la clase y se puede acceder a ella directamente desde la clase.

2. "contadorPersona" es el nombre de la variable. Puede tener cualquier nombre válido según las reglas de nomenclatura de JavaScript.

3. El operador de asignación "=" se utiliza para asignar un valor a la variable. En este caso, se le asigna el valor inicial de 0.

En resumen, esta línea de código declara una variable estática llamada "contadorPersona" en la clase. Esta variable se utilizará para realizar un seguimiento del número de instancias creadas de la clase "Persona" o cualquier otra funcionalidad relacionada con el conteo. El valor inicial de la variable se establece en 0.

# `Codigo:`
     static contadorPersona = 0;

Completando Explicacion:

Este código muestra los valores de las variables estáticas "contadorPersona" de las clases "Persona" y "Empleado". Aquí está la explicación de cómo funciona:

1. La línea de código "console.log(Persona.contadorPersona);" muestra en la consola el valor de la variable estática "contadorPersona" de la clase "Persona". 

- La sintaxis "Persona.contadorPersona" se refiere directamente a la variable estática "contadorPersona" de la clase "Persona" sin necesidad de crear una instancia de la clase.
- Al acceder a una variable estática de esta manera, se obtiene su valor actual.

2. La línea de código "console.log(Empleado.contadorPersona);" muestra en la consola el valor de la variable estática "contadorPersona" de la clase "Empleado".

- Al igual que en el caso anterior, la sintaxis "Empleado.contadorPersona" se utiliza para acceder directamente a la variable estática "contadorPersona" de la clase "Empleado".
- También en este caso, no se requiere una instancia de la clase para acceder a la variable estática.

En resumen, estas líneas de código imprimen en la consola los valores actuales de las variables estáticas "contadorPersona" de las clases "Persona" y "Empleado". Esto permite visualizar la información de seguimiento o conteo almacenada en estas variables estáticas.

# `Codigo:`
    console.log(Persona.contadorPersona);
    console.log(Empleado.contadorPersona);

# Gutiérrez, René Agustín - Video 4
###

Explicando el Paso a Paso:

La línea de código "static contadorPersona = 0;" declara una variable estática llamada "contadorPersona" en la clase. Esta variable se inicializa con el valor 0.

La línea de código "email = 'valor default email';" declara una variable no estática llamada "email" y le asigna el valor de la cadena de texto "valor default email".

Aquí tienes una explicación paso a paso de cómo funcionan estas líneas de código:

1. "static contadorPersona = 0;" declara una variable estática llamada "contadorPersona" en la clase. Al ser estática, esta variable pertenece a la clase en sí misma y no a las instancias individuales de la clase. La inicialización de la variable con el valor 0 significa que se establece un valor inicial para realizar un seguimiento o contar algo específico relacionado con la clase.

2. "email = 'valor default email';" declara una variable llamada "email". A diferencia de la variable estática anterior, esta es una variable no estática, lo que significa que su alcance y vida útil están limitados a un objeto específico de la clase. La variable se inicializa con el valor de la cadena de texto "valor default email", lo que proporciona un valor predeterminado en caso de que no se le asigne otro valor específico.

En resumen, estas líneas de código declaran y asignan valores iniciales a dos variables diferentes. "static contadorPersona = 0;" establece un valor inicial para la variable estática "contadorPersona" de la clase, mientras que "email = 'valor default email';" establece un valor inicial para la variable no estática "email" en un objeto específico.

# `Codigo:`
     static contadorPersona = 0;// atributo estatico
     email= "valor default email"; // atributo no estatico

Completando Explicacion:

La línea de código "console.log(persona1.email);" intenta mostrar en la consola el valor del atributo "email" del objeto "persona1".

- "persona1" es una instancia de la clase "Persona", creada previamente con el nombre "Martin Perez".
- El atributo "email" no está definido explícitamente en la clase "Persona" ni en el objeto "persona1". En el código que has proporcionado, esta línea está comentada, lo que significa que no se ejecutará y no se mostrará ningún valor en la consola. Por lo tanto, no se puede proporcionar una explicación sobre el resultado o comportamiento de esta línea en particular.

La línea de código "console.log(empleado1.email);" también intenta mostrar en la consola el valor del atributo "email" del objeto "empleado1".

- "empleado1" es una instancia de la clase "Empleado", creada previamente con el nombre "Maria Gimenez" y el departamento "Sistemas".
- Sin embargo, en el código que has proporcionado, el atributo "email" no está definido explícitamente en la clase "Empleado" ni en el objeto "empleado1". Esta línea también está comentada, por lo que no se ejecutará y no se mostrará ningún valor en la consola.

La línea de código "console.log(Persona.email);" intenta mostrar en la consola el valor del atributo estático "email" de la clase "Persona".

- Sin embargo, en el código que has proporcionado, la clase "Persona" no tiene un atributo estático llamado "email". Por lo tanto, esta línea de código no tiene ningún efecto y no mostrará ningún valor en la consola.

En resumen, estas líneas de código intentan mostrar en la consola los valores de los atributos "email" de los objetos "persona1" y "empleado1", así como el valor del atributo estático "email" de la clase "Persona". Sin embargo, debido a que estas líneas están comentadas y los atributos no están definidos en el código que has proporcionado, no se mostrarán valores en la consola.

# `Codigo:`
    console.log(persona1.email);
    console.log(empleado1.email);
    console.log(Persona.email); No se puede acceder desde la clase

# Espinola, Renzo Oscar - Video 5 y 6
###

Aquí está la explicación paso a paso del código:

1. En la definición del constructor de la clase "Persona", se reciben dos parámetros: "nombre" y "apellido". 

2. Dentro del constructor, se asignan los valores de "nombre" y "apellido" a los atributos correspondientes de la instancia actual de la clase. Es decir, "this.nombre" se asigna con el valor de "nombre" y "this.apellido" se asigna con el valor de "apellido".

3. Se incrementa el valor de la variable estática "contadorPersona" de la clase "Persona" utilizando el operador "++". Este incremento se realiza antes de asignar el valor a "this.idPersona", lo que significa que el valor de "contadorPersona" se incrementará en 1 y luego se asignará a "this.idPersona".

4. La función "nombreCompleto()" devuelve una cadena de texto que incluye el "idPersona", el "nombre" y el "apellido" separados por espacios.

5. La línea de código "console.log(persona1.toString())" muestra en la consola el resultado de llamar al método "toString()" en el objeto "persona1". Este método es heredado de la clase "Object" y se ha sobrescrito en la clase "Persona" para devolver el resultado de llamar a "nombreCompleto()".

6. Las líneas de código "console.log(persona2.toString())", "console.log(empleado1.toString())" y "console.log(Persona.contadorPersona);" siguen el mismo patrón que la explicación anterior. Se muestran en la consola los resultados de llamar a "toString()" en los objetos "persona2" y "empleado1", y el valor actual de "contadorPersona" en la clase "Persona".

7. La línea de código "let persona3 = new Persona('Carla','Pertosi');" crea una nueva instancia de la clase "Persona" con los valores "Carla" y "Pertosi" para "nombre" y "apellido", respectivamente.

8. La línea de código "console.log(persona3.toString())" muestra en la consola el resultado de llamar a "toString()" en el objeto "persona3", que mostrará el "idPersona", "nombre" y "apellido" de acuerdo con la implementación de "nombreCompleto()".

9. Finalmente, la línea de código "console.log(Persona.contadorPersona);" muestra en la consola el valor actual de "contadorPersona" en la clase "Persona" después de la creación de la instancia "persona3".

# `Codigo:`
      constructor(nombre, apellido){
          this.nombre = nombre;
          this.apellido = apellido;
	  this.idPersona =  ++Persona.contadorPersona;
      }

      nombreCompleto(){
          return this.idPersona+' '+this._nombre+' '+this._apellido;
      }
      console.log(persona1.toString())
      console.log(persona2.toString())
      console.log(empleado1.toString())
      console.log(Persona.contadorPersona);
      let persona3 = new Persona('Carla','Pertosi');
      console.log(persona3.toString())
      console.log(Persona.contadorPersona);

# Balbuena, Fernando Nicolas - Video 7
###

Explicación paso a paso del código:

1. La línea de código "static get MAX_OBJ(){ return 5; }" define un método estático llamado "MAX_OBJ" en la clase "Persona". Este método se utiliza para simular una constante y devuelve el valor numérico 5.

2. En el constructor de la clase "Persona", se reciben dos parámetros: "nombre" y "apellido". Luego se asignan los valores de "nombre" y "apellido" a los atributos correspondientes de la instancia actual de la clase.

3. Dentro del constructor, se verifica si el valor de "contadorPersona" (una variable estática de la clase "Persona") es menor que el valor de "MAX_OBJ" (el método estático). Si es así, se incrementa el valor de "contadorPersona" en 1 y se asigna a "this.idPersona" para asignar un ID único a la instancia actual de la clase "Persona". Si "contadorPersona" supera el valor de "MAX_OBJ", se muestra un mensaje en la consola indicando que se ha superado el máximo de objetos permitidos.

4. La línea de código "console.log(Persona.MAX_OBJ);" muestra en la consola el valor de la constante simulada "MAX_OBJ" de la clase "Persona". En este caso, mostrará el valor 5.

5. La línea de código "Persona.MAX_OBJ = 10;" intenta modificar el valor de la constante simulada "MAX_OBJ" en la clase "Persona". Sin embargo, debido a que el método "get" se utiliza para obtener el valor de "MAX_OBJ" y no se ha proporcionado un método "set" correspondiente, la asignación no tiene efecto y el valor de "MAX_OBJ" sigue siendo 5.

6. La línea de código "console.log(Persona.MAX_OBJ);" muestra nuevamente en la consola el valor de la constante simulada "MAX_OBJ" de la clase "Persona". Aunque se intentó modificar su valor previamente, sigue mostrando el valor original de 5 porque no se pudo modificar.

En resumen, este código define un método estático "MAX_OBJ" en la clase "Persona" para simular una constante y establece un límite máximo para el número de objetos "Persona" que se pueden crear. Se muestra el valor de la constante, se intenta modificar sin éxito y se muestra nuevamente su valor original.

# `Codigo:`
      static get MAX_OBJ(){  //Este metodo simula una constante
        return 5;
    }

    constructor(nombre, apellido){
        this.nombre = nombre;
        this.apellido = apellido;
        //Balbuena Fernando Nicolas
        if(Persona.contadorPersona < Persona.MAX_OBJ){
            this.idPersona =  ++Persona.contadorPersona; 
        }
        else{
            console.log('Se ha superado el maximo de objetos permitidos ')
        }
        
        //console.log('Se incrementa el contador: '+Persona.contadorObjetosPersona);
    }

      console.log(Persona.MAX_OBJ);
      Persona.MAX_OBJ = 10;
      console.log(Persona.MAX_OBJ); //No se puede modificar

#
 URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVASCRIPT/TSLeccion05