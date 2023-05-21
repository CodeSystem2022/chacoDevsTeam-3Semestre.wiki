<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p> 

# Valladares Juan Ignacio - Distintas formas de crear un objeto 
###
Este código en JavaScript define una clase llamada "Persona" que tiene un constructor y algunos métodos.

Paso a paso, aquí está el detalle del código:

1. Se define la clase "Persona" utilizando la palabra clave "class". Esto permite crear objetos de tipo "Persona".

2. El constructor de la clase "Persona" se define utilizando la palabra clave "constructor". Recibe dos parámetros: "nombre" y "apellido". Dentro del constructor, se inicializan las propiedades de la clase "this.persona" y "this.apellido" con los valores pasados como parámetros.

3. Luego, se define un getter para la propiedad "apellido" utilizando la sintaxis "get apellido()". Este getter devuelve el valor de la propiedad privada "_apellido".

4. A continuación, se define un setter para la propiedad "apellido" utilizando la sintaxis "set apellido(apellido)". Este setter asigna el valor del parámetro "apellido" a la propiedad privada "_apellido".

5. Se crea una instancia de la clase "Persona" llamada "persona1" utilizando el operador "new". Se pasan los valores "Martin" y "Perez" como argumentos al constructor. Esto crea un nuevo objeto "persona1" con las propiedades "persona" y "apellido" establecidas en "Martin" y "Perez", respectivamente.

6. Se imprime en la consola el valor de "persona1.apellido" utilizando la función "console.log". Esto muestra el valor de la propiedad "apellido" de "persona1", que en este caso es "Perez".

7. Se imprime en la consola el objeto "persona1" utilizando la función "console.log". Esto muestra el objeto completo "persona1" y sus propiedades.

8. Se crea una segunda instancia de la clase "Persona" llamada "persona2" utilizando el operador "new". Se pasan los mismos valores "Martin" y "Perez" como argumentos al constructor. Esto crea otro objeto "persona2" con las mismas propiedades que "persona1".

9. Se imprime en la consola el valor de "persona2.apellido" utilizando la función "console.log". Esto muestra el valor de la propiedad "apellido" de "persona2", que también es "Perez".

10. Se imprime en la consola el objeto "persona2" utilizando la función "console.log". Esto muestra el objeto completo "persona2" y sus propiedades.

En resumen, este código define una clase "Persona" con un constructor para crear objetos con propiedades "persona" y "apellido". Además, utiliza getters y setters para acceder y modificar el valor de la propiedad "apellido". Luego, crea dos instancias de la clase "Persona" y muestra sus propiedades y valores en la consola.

# `Codigo:`
##
class Persona{
    constructor(nombre, apellido){
        this.persona = nombre;
        this.apellido = apellido;
    }

    get apellido(){
        return this._apellido;
    }

    set apellido(apellido){
        this._apellido = apellido;
    }
}

let persona1 =new Persona('Martin', 'Perez');

console.log(persona1.apellido);

console.log(persona1);

let persona2 =new Persona('Martin', 'Perez');

console.log(persona2.apellido)

console.log(persona2);



# Espinola Renzo Oscar Alejo - El uso de call
##
 Paso a paso del código:

1. Primero, se define una clase llamada "Empleado" que extiende o hereda de la clase "Persona". Esto significa que la clase "Empleado" adquiere todas las propiedades y métodos de la clase "Persona".

2. Dentro de la clase "Empleado", se define un constructor que acepta tres parámetros: "nombre", "apellido" y "departamento". El constructor utiliza la palabra clave "super" para llamar al constructor de la clase "Persona" y pasarle los parámetros "nombre" y "apellido".

3. Dentro del constructor de "Empleado", se asigna el valor del parámetro "departamento" a la propiedad "_departamento" de la instancia actual (es decir, el objeto que se está creando).

4. A continuación, se define un getter llamado "departamento" que devuelve el valor de la propiedad "_departamento". Esto permite acceder al departamento de un empleado utilizando la notación de punto, por ejemplo, "empleado1.departamento".

5. Luego, se define un setter llamado "departamento" que recibe un parámetro "departamento" y asigna su valor a la propiedad "_departamento" de la instancia actual. Esto permite cambiar el departamento de un empleado utilizando la notación de asignación, por ejemplo, "empleado1.departamento = 'Ventas'".

6. Después de la definición de la clase "Empleado", se crea una instancia de "Empleado" llamada "empleado1" utilizando el constructor y se le pasan los valores 'Maria', 'Gimenez' y 'Sistemas' para los parámetros "nombre", "apellido" y "departamento", respectivamente.

7. Luego, se utiliza el console.log para imprimir en la consola el objeto "empleado1". Esto mostrará todas las propiedades y métodos del objeto "empleado1".

8. Finalmente, se utiliza console.log para imprimir en la consola el valor de la propiedad "nombre" del objeto "empleado1". Esto mostrará el nombre del empleado, en este caso, 'Maria'.

En resumen, el código define una clase "Empleado" que hereda de la clase "Persona" y crea una instancia de "Empleado" llamada "empleado1". Luego, se muestra en la consola el objeto "empleado1" y el valor de su propiedad "nombre".

# `Codigo:`
##
class Empleado extends Persona{

    constructor(nombre, apellido, departamento){
        super(nombre, apellido)
        this._departamento = departamento;
    }

    get departamento(){
        return this._departamento;
    }

    set departamento(departamento){
        this._departamento = departamento;
    }

}

let empleado1 = new Empleado('Maria', 'Gimenez','Sistemas');

console.log(empleado1);

console.log(empleado1.nombre);

# Juan Carlos Gutierrez - Constructores de objetos y Agregar metodos al constructor 

##
Muestra la definición de una función llamada "Persona3" que se utiliza como un constructor para crear objetos de tipo persona. A continuación, te explicaré paso a paso cómo funciona el código:

1. Primero, se define la función "Persona3" con tres parámetros: nombre, apellido y email. Estos parámetros se utilizan para inicializar las propiedades del objeto que se va a crear.

2. Dentro de la función, se utilizan las palabras clave "this" para referirse al objeto que se está creando. Se asignan los valores de los parámetros a las propiedades correspondientes del objeto utilizando la sintaxis "this.propiedad = valor".

3. A continuación, se define una función llamada "nombreCompleto" dentro de la función "Persona3". Esta función concatena el nombre y el apellido del objeto y devuelve el resultado.

4. Después de definir la función "Persona3", se crea un objeto llamado "padre" utilizando el constructor "Persona3". Se pasan los valores 'Leo', 'Lopes' y 'lopezl@gmail.com' como argumentos para inicializar las propiedades del objeto.

5. Luego, se actualiza el valor de la propiedad "nombre" del objeto "padre" a 'Luis' utilizando la sintaxis "objeto.propiedad = nuevoValor".

6. Se muestra el objeto "padre" en la consola utilizando la función "console.log".

7. A continuación, se llama a la función "nombreCompleto" del objeto "padre" utilizando la sintaxis "objeto.nombreCompleto()". Esto devuelve el nombre completo del padre ('Luis Lopes') y se muestra en la consola mediante otro "console.log".

8. Luego, se crea un objeto llamado "madre" utilizando el constructor "Persona3". Se pasan los valores 'Laura', 'contrera' y 'contrera@gmail.com' como argumentos para inicializar las propiedades del objeto.

9. Se muestra el objeto "madre" en la consola utilizando la función "console.log".

10. Finalmente, se llama a la función "nombreCompleto" del objeto "madre" utilizando la sintaxis "objeto.nombreCompleto()". Esto devuelve el nombre completo de la madre ('Laura contrera') y se muestra en la consola mediante otro "console.log".

En resumen, el código crea objetos de tipo persona utilizando el constructor "Persona3" y muestra información sobre ellos en la consola, incluyendo su nombre completo.

# `Codigo:` 
##


function Persona3(nombre, apellido, email){
    this.nombre = nombre;
    this.apellido = apellido;
    this.email = email;

    this.nombreCompleto = function(){
        return this.nombre + " " + this.apellido;
}

}

let padre =new Persona3('Leo', 'Lopes','lopezl@gmail.com');

padre.nombre ='Luis'; 

console.log(padre);

console.log(padre.nombreCompleto()); 

let madre = new Persona3('Laura','contrera','contrera@gmail.com');

console.log(madre);

console.log(madre.nombreCompleto());


#
 URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVASCRIPT/TSLeccion05)

