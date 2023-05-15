<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

# Clase 5 Objetos Parte 2.
## Métodos get y set Parte 1 y 2
### Gutiérrez, Alejo Hernán
Se modifica el objeto Persona creado anteriormente. 
#### **Propiedades**:

nombre: una cadena de texto que representa el nombre de la persona.
apellido: una cadena de texto que representa el apellido de la persona.
email: una cadena de texto que representa la dirección de correo electrónico de la persona.
edad: un número entero que representa la edad de la persona.
idioma: una cadena de texto que representa el idioma de la persona.

#### **Métodos**:

lang (get y set): El método "lang" es una propiedad de acceso que permite obtener y establecer el valor del idioma de la persona. Al obtener el valor (mediante el uso de la sintaxis persona.lang), devuelve el idioma en mayúsculas. Al establecer el valor (mediante el uso de la sintaxis persona.lang = 'nuevoIdioma'), establece el valor del idioma en mayúsculas.
nombreCompleto: El método "nombreCompleto" devuelve una cadena de texto que combina el nombre y el apellido de la persona.
nombreEdad (get): El método "nombreEdad" es una propiedad de acceso que devuelve una cadena de texto que incluye el nombre y la edad de la persona.
En resumen, el objeto "persona" representa información personal básica de una persona y proporciona métodos para acceder y manipular esa información.

Luego modificamos lo que mostrabamos en el console log con lo siguiente: 

console.log('Comenzamos a utilizar el método get');

Este código registra un mensaje en la consola que indica el inicio del uso del método de acceso get.
console.log(persona.nombreEdad);

Este código imprime en la consola el resultado de acceder al método de acceso nombreEdad del objeto persona. El método nombreEdad devuelve una cadena de texto que incluye el nombre y la edad de la persona. El resultado se muestra en la consola.
console.log('Comenzamos con el método get y set para idiomas');

Este código registra un mensaje en la consola que indica el inicio del uso de los métodos de acceso get y set para el idioma.
persona.lang = 'en';

Este código establece el valor del idioma de la persona mediante el uso del método de acceso set para el idioma. El valor se establece como 'en', que representa el idioma inglés.
console.log(persona.lang);

Este código imprime en la consola el resultado de acceder al método de acceso lang del objeto persona. El método lang devuelve el idioma en mayúsculas. En este caso, el resultado mostrado en la consola sería 'EN', ya que se estableció el idioma en inglés ('en') utilizando el método de acceso set.
En resumen, el código muestra el uso del método de acceso nombreEdad para obtener una cadena de texto que incluye el nombre y la edad de la persona. Además, ilustra el uso de los métodos de acceso get y set para el idioma, donde se establece y se obtiene el valor del idioma en mayúsculas. Los mensajes en la consola proporcionan información sobre el flujo del programa.

##  Constructores de objetos
### Gutiérrez, Juana Natalia

Creamos un constructor llamado "Persona3" que se utiliza para crear objetos de tipo persona con las siguientes propiedades:

nombre: Representa el nombre de la persona y se inicializa con el valor proporcionado al llamar a la función constructora.
apellido: Representa el apellido de la persona y se inicializa con el valor proporcionado al llamar a la función constructora.
email: Representa la dirección de correo electrónico de la persona y se inicializa con el valor proporcionado al llamar a la función constructora.
Esta función constructora se utiliza para crear nuevos objetos de tipo persona al llamarla utilizando la sintaxis new Persona3(nombre, apellido, email), donde nombre, apellido y email son los valores que se desean asignar a las propiedades correspondientes del objeto persona.

La función constructora sigue la convención de JavaScript de utilizar this para referirse al objeto actual que se está creando. Cada propiedad se asigna al objeto actual utilizando la notación de punto.

En resumen, la función constructora "Persona3" permite crear objetos de tipo persona con propiedades como nombre, apellido y email. Cada vez que se llama a la función con valores específicos, se crea un nuevo objeto persona con esas propiedades.

Luego crea una nueva instancia de la clase Persona3 utilizando la sintaxis new Persona3('Leo', 'Lopez', 'lopezl@gmail.com'). La nueva instancia se asigna a la variable padre.

La variable padre representa un objeto de tipo persona con las siguientes propiedades:

nombre: El valor es 'Leo', que se pasó como argumento al llamar a la función constructora.
apellido: El valor es 'Lopez', que se pasó como argumento al llamar a la función constructora.
email: El valor es '[lopezl@gmail.com](mailto:lopezl@gmail.com)', que se pasó como argumento al llamar a la función constructora.
En resumen, la línea de código crea un nuevo objeto de tipo persona y lo asigna a la variable padre. Este objeto de persona tiene un nombre de 'Leo', un apellido de 'Lopez' y un correo electrónico de '[lopezl@gmail.com](mailto:lopezl@gmail.com)'.

Luego crea una nueva instancia de la clase Persona3 utilizando la sintaxis new Persona3('Laura', 'Contrera', 'contreral@gmail.com'). La nueva instancia se asigna a la variable madre.

La variable madre representa un objeto de tipo persona con las siguientes propiedades:

nombre: El valor es 'Laura', que se pasó como argumento al llamar a la función constructora.
apellido: El valor es 'Contrera', que se pasó como argumento al llamar a la función constructora.
email: El valor es '[contreral@gmail.com](mailto:contreral@gmail.com)', que se pasó como argumento al llamar a la función constructora.
En resumen, la línea de código crea un nuevo objeto de tipo persona y lo asigna a la variable madre. Este objeto de persona tiene un nombre de 'Laura', un apellido de 'Contrera' y un correo electrónico de '[contreral@gmail.com](mailto:contreral@gmail.com)'.

##  Agregar métodos al constructor del objeto
### Gutiérrez, Juan Carlos

Creamos una función anónima asignada a la propiedad nombreComleto del objeto actual (this). La función devuelve una cadena de texto que combina el valor de las propiedades nombre y apellido del objeto.

La función se puede llamar utilizando la sintaxis objeto.nombreComleto(), donde objeto es una instancia del objeto al que pertenece esta función.

La función nombreComleto realiza lo siguiente:

Concatena el valor de la propiedad nombre del objeto actual (this.nombre) con un espacio en blanco y el valor de la propiedad apellido del objeto actual (this.apellido).
Devuelve la cadena de texto resultante, que representa el nombre completo de la persona.
En resumen, la función nombreComleto permite obtener el nombre completo de una persona a partir de las propiedades nombre y apellido del objeto al que pertenece.

padre.nombre = 'Luis';

Esta línea de código asigna el valor 'Luis' a la propiedad nombre del objeto padre. Esto significa que se cambia el nombre del padre a 'Luis'.
console.log(padre.nombreComleto());

Esta línea de código imprime en la consola el resultado de llamar al método nombreComleto() del objeto padre. El método nombreComleto() devuelve una cadena de texto que combina el nombre y el apellido del objeto padre. El resultado impreso en la consola será el nombre completo del padre.
console.log(madre.nombreComleto());

Esta línea de código imprime en la consola el resultado de llamar al método nombreComleto() del objeto madre. El método nombreComleto() devuelve una cadena de texto que combina el nombre y el apellido del objeto madre. El resultado impreso en la consola será el nombre completo de la madre.
En resumen, el código realiza cambios en la propiedad nombre del objeto padre y luego muestra en la consola el nombre completo tanto del padre como de la madre utilizando el método nombreComleto().

##  Distintas formas de crear objetos
### Balbuena, Fernando Nicolas

console.log(persona4.nombreCompleto2.apply(persona5, arreglo));

Esta línea de código muestra en la consola el resultado de llamar al método nombreCompleto2 del objeto persona4 utilizando el método apply(). El método apply() se utiliza para invocar una función pasando un objeto específico como el valor de this y un arreglo de argumentos. En este caso, se utiliza persona5 como el objeto al que se le asigna el valor de this, y arreglo es el arreglo de argumentos que se pasa al método. El resultado impreso en la consola será 'Balbuena Fernando Nicolas'.
Comentarios explicativos:

Los comentarios en el código proporcionan información sobre diferentes formas de crear objetos en JavaScript y ofrecen recomendaciones sobre cuál opción es más adecuada.

Se presentan diferentes casos para crear objetos de diferentes tipos:

Caso objeto 1: Se utiliza la sintaxis new Object() para crear un objeto vacío. Esta forma es formal pero menos común en la práctica.

Caso objeto 2: Se utiliza la sintaxis de llaves {} para crear un objeto vacío. Esta opción es más breve y recomendada en la mayoría de los casos.

Caso String 1: Se utiliza la sintaxis new String('Hola') para crear un objeto de tipo String. Esta es la forma formal, pero en la práctica se utiliza la sintaxis simplificada (Caso String 2).

Caso String 2: Se utiliza la sintaxis 'Hola' para crear un objeto de tipo String. Esta es la sintaxis simplificada y recomendada para crear cadenas de texto.

Caso con números 1: Se utiliza la sintaxis new Number(1) para crear un objeto de tipo Number. Esta forma es formal pero no recomendada en la mayoría de los casos.

Caso con números 2: Se utiliza la sintaxis 1 para crear un objeto de tipo Number. Esta es la sintaxis recomendada y simplificada para trabajar con números.

Caso boolean 1: Se utiliza la sintaxis new Boolean(false) para crear un objeto de tipo Boolean. Esta forma es formal pero no recomendada en la mayoría de los casos.

Caso boolean 2: Se utiliza la sintaxis false para crear un objeto de tipo Boolean. Esta es la sintaxis recomendada y simplificada para trabajar con valores booleanos.

Caso Arreglos 1: Se utiliza la sintaxis new Array() para crear un arreglo vacío. Esta forma es formal pero menos común en la práctica.

Caso Arreglos 2: Se utiliza la sintaxis [] para crear un arreglo vacío. Esta es la sintaxis recomendada y simplificada para crear arreglos.

Caso Fuction 1: Se utiliza la sintaxis new function(){} para crear una función anónima. Todo lo que sigue a new se considera un objeto, y en este caso, se crea una función anónima como objeto. Esta forma es menos común en comparación con la sintaxis de declaración de función o expresión de función.

## Uso de prototype
### Valladares, Juan Ignacio
Primero debemos modificar unos campos del objeto padre

padre.telefono = '549261828221';

Esta línea de código asigna el valor '549261828221' a la propiedad telefono del objeto padre. Esto significa que se agrega la propiedad telefono con el valor especificado al objeto padre.
console.log(madre.telefono);

Esta línea de código imprime en la consola el valor de la propiedad telefono del objeto madre. Si la propiedad telefono existe en el objeto madre, se imprimirá su valor. De lo contrario, se imprimirá undefined.
Persona3.prototype.telefono = '2618383832';

Esta línea de código agrega la propiedad telefono al prototipo de la función constructora Persona3. Esto significa que todas las instancias de Persona3 tendrán acceso a esta propiedad a través de la herencia prototípica.
console.log(padre);

Esta línea de código imprime en la consola el objeto padre, incluyendo todas sus propiedades. El resultado mostrará las propiedades nombre, apellido, email y la nueva propiedad telefono con el valor '549261828221'.
console.log(madre.telefono);

Esta línea de código imprime en la consola el valor de la propiedad telefono del objeto madre. Si la propiedad telefono existe en el objeto madre, se imprimirá su valor. De lo contrario, se buscará en el prototipo y se imprimirá el valor del prototipo.
madre.telefono = '5492618383832';

Esta línea de código asigna el valor '5492618383832' a la propiedad telefono del objeto madre. Esto significa que se agrega la propiedad telefono con el valor especificado al objeto madre, creando una propiedad independiente en el objeto madre que sobrescribe la propiedad del prototipo.
console.log(madre.telefono);

Esta línea de código imprime en la consola el valor de la propiedad telefono del objeto madre. Como se asignó un valor específico en el paso anterior, se imprimirá el valor '5492618383832'.
En resumen, el código realiza operaciones de asignación de valores a propiedades y muestra el resultado de acceder a esas propiedades en diferentes objetos. También muestra cómo agregar propiedades al prototipo de una función constructora y cómo las propiedades pueden ser independientes en cada objeto o heredadas del prototipo.

## Uso de Call
### Gimenez Rios, Tatiana Tamara

El código proporcionado define dos objetos (persona4 y persona5) y realiza las siguientes acciones:

persona4:

El objeto persona4 tiene las propiedades nombre y apellido, que representan el nombre y el apellido de una persona, respectivamente.
También tiene el método nombreComleto2, que acepta dos argumentos (titulo y telefono).
El método nombreComleto2 combina los valores de titulo, nombre, apellido y telefono para crear una cadena de texto que representa el nombre completo y el título de la persona junto con su número de teléfono.
Para acceder a las propiedades nombre y apellido del objeto actual (persona4), se utiliza la sintaxis this.nombre y this.apellido.
persona5:

El objeto persona5 tiene las propiedades nombre y apellido, que representan el nombre y el apellido de otra persona, respectivamente.
console.log(persona4.nombreComleto2('Lic.', '549261848485'));:

Esta línea de código muestra en la consola el resultado de llamar al método nombreComleto2 del objeto persona4 y pasar los argumentos 'Lic.' y '549261848485'.
El método nombreComleto2 combina los argumentos proporcionados con los valores de nombre y apellido del objeto persona4 y devuelve una cadena de texto con el formato titulo: nombre apellido telefono.
El resultado impreso en la consola será 'Lic.: Juan Perez 549261848485'.
console.log(persona4.nombreComleto2.call(persona5, 'Ing.', '5492618585856'));:

Esta línea de código muestra en la consola el resultado de llamar al método nombreComleto2 del objeto persona4, pero utilizando el método call() para establecer explícitamente el valor de this como el objeto persona5.
Al utilizar call(persona5, 'Ing.', '5492618585856'), el objeto persona5 se convierte en el objeto al que se asigna el valor de this dentro del método nombreComleto2.
El resultado impreso en la consola será 'Ing.: Carlos Lara 5492618585856', ya que ahora se utiliza el nombre y el apellido del objeto persona5 en lugar de los valores de nombre y apellido del objeto persona4.
En resumen, el código crea objetos persona4 y persona5 con propiedades de nombre y apellido, y el método nombreComleto2 se utiliza para combinar información personal y mostrarla en la consola. Se utiliza call() para cambiar el objeto de contexto y utilizar diferentes valores para crear la cadena de texto.

## Uso de Apply
### Espinola, Renzo Oscar Alejo

El código proporcionado realiza las siguientes acciones y muestra los resultados en la consola:

nombreCompleto2: function(titulo, telefono){...}:

El código define una función llamada nombreCompleto2 que acepta dos parámetros: titulo y telefono.
Dentro de la función, se construye una cadena de texto concatenando los valores de titulo, nombre, apellido y telefono.
El resultado de la concatenación se devuelve como el resultado de la función.
console.log(persona4.nombreCompleto2('Lic.', '549261848485'));:

Esta línea de código llama al método nombreCompleto2 del objeto persona4 y pasa los argumentos 'Lic.' y '549261848485'.
El método nombreCompleto2 combina los argumentos proporcionados con los valores de nombre y apellido del objeto persona4, y devuelve una cadena de texto con el formato titulo: nombre apellido telefono.
El resultado impreso en la consola será 'Lic.: Juan Perez 549261848485'.
console.log(persona4.nombreCompleto2.call(persona5, 'Ing.', '5492618585856'));:

Esta línea de código utiliza el método call() para llamar al método nombreCompleto2 del objeto persona4 y establecer explícitamente el valor de this como el objeto persona5.
Al utilizar call(persona5, 'Ing.', '5492618585856'), el objeto persona5 se convierte en el objeto al que se asigna el valor de this dentro del método nombreCompleto2.
El resultado impreso en la consola será 'Ing.: Carlos Lara 5492618585856', ya que ahora se utiliza el nombre y el apellido del objeto persona5 en lugar de los valores de nombre y apellido del objeto persona4.
let arreglo = ['Ing.','5492618686865'];:

Se define un arreglo llamado arreglo que contiene dos elementos: 'Ing.' y '5492618686865'.
console.log(persona4.nombreCompleto2.apply(persona5,arreglo));:

Esta línea de código utiliza el método apply() para llamar al método nombreCompleto2 del objeto persona4 y establecer explícitamente el valor de this como el objeto persona5.
Además, el arreglo arreglo se pasa como argumento a la función nombreCompleto2.
El método apply() toma un arreglo de argumentos y los pasa como argumentos individuales a la función.
En este caso, se pasa el contenido de arreglo como argumentos a nombreCompleto2, lo que resulta en una llamada equivalente a persona4.nombreCompleto2('Ing.', '5492618686865').
El resultado impreso en la consola será 'Ing.: Carlos Lara 5492618686865', ya que ahora se utiliza el nombre y el apellido del objeto persona5 junto con los valores proporcionados en el arreglo.
En resumen, el código muestra cómo llamar al método nombreCompleto2 con diferentes objetos y argumentos utilizando los métodos call() y apply().

GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVASCRIPT/TSLeccion04