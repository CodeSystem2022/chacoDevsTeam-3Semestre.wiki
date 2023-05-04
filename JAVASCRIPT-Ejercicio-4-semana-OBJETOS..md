<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

# Objetos, introducción y métodos en JavaScrip.
## Script 01-04.Objetos.js
### -Balbuena Fernando Nicolas
let x = 10;: crea una variable llamada x y le asigna el valor de 10.

console.log(x.length);: intenta acceder a la propiedad length de la variable x, pero como x es un número y no un objeto, no tiene una propiedad length. Esto imprimirá undefined en la consola.

console.log('Tipos Primitivos');: imprime el string 'Tipos Primitivos' en la consola.

let persona = {...}: crea un objeto llamado persona con cuatro propiedades: nombre, apellido, email y edad, y un método llamado nombreCompleto que concatena el nombre y el apellido y los devuelve como un string.

console.log(persona.nombre);: imprime el valor de la propiedad nombre del objeto persona en la consola.

console.log(persona.apellido);: imprime el valor de la propiedad apellido del objeto persona en la consola.

console.log(persona.email);: imprime el valor de la propiedad email del objeto persona en la consola.

console.log(persona.edad);: imprime el valor de la propiedad edad del objeto persona en la consola.

console.log(persona);: imprime el objeto persona completo en la consola.

console.log(persona.nombreCompleto());: llama al método nombreCompleto() del objeto persona y devuelve el resultado en la consola.

console.log('Ejecutando con un objeto');: imprime el string 'Ejecutando con un objeto' en la consola.

console.log('Creamos un nuevo objeto');: imprime el string 'Creamos un nuevo objeto' en la consola.

### -Gutierrez, Rene Agustin
let persona2 = new Object();: crea un nuevo objeto vacío y lo asigna a la variable persona2.

persona2.nombre = "Juan";: agrega la propiedad nombre al objeto persona2 y le asigna el valor "Juan".

persona2.direccion = "Salada 14";: agrega la propiedad direccion al objeto persona2 y le asigna el valor "Salada 14".

persona2.telefono = "5492618282821";: agrega la propiedad telefono al objeto persona2 y le asigna el valor "5492618282821".

console.log(persona2.telefono);: imprime el valor de la propiedad telefono del objeto persona2 en la consola.

### -Valdez, Carlos Federico
console.log(persona['apellido']);: intenta acceder al valor de la propiedad apellido del objeto persona utilizando la notación de corchetes, lo que es equivalente a persona.apellido. Esto imprimirá el valor de la propiedad apellido en la consola.

La primera sección del código utiliza un ciclo for-in para imprimir las propiedades y valores del objeto persona. La sintaxis for(propiedad in persona) se utiliza para iterar sobre las propiedades del objeto persona, y console.log(propiedad) y console.log(persona[propiedad]) se utilizan para imprimir el nombre de cada propiedad y su valor correspondiente, respectivamente.

### -Gutierrez, Alejo Hernan
La siguiente sección del código muestra cómo se puede cambiar y eliminar propiedades de un objeto. En este caso, se cambia el nombre de la propiedad apellida a Betancud (probablemente un error de escritura) y luego se elimina con la sentencia delete persona.apellida. El objeto modificado se imprime con console.log(persona).

### -Gimenez Rios, Tatiana Tamara
La siguiente sección del código muestra cuatro formas diferentes de imprimir los valores del objeto persona. La primera forma es concatenar cada valor de cada propiedad utilizando el operador +. La segunda forma utiliza un ciclo for-in para imprimir cada valor del objeto. La tercera forma utiliza la función Object.values() para crear un array con los valores del objeto, que se imprime con console.log(). La cuarta forma utiliza el método JSON.stringify() para convertir el objeto en una cadena JSON, que se imprime con console.log().

## index.html
### -Valladares, juan Ignacio
Aquí hay una explicación detallada de cada línea del código:

\<!DOCTYPE html>: Es una declaración que se coloca al principio de un documento HTML para informar al navegador que se está utilizando la versión más reciente de HTML. En este caso, el tipo de documento es HTML5.

\<html lang="es">: La etiqueta \<html> es el elemento principal de un documento HTML. El atributo lang se utiliza para especificar el idioma principal del documento. En este caso, el idioma es español.

\<head>: Es un elemento que contiene información sobre el documento que no se muestra en la página. Esta información incluye el título de la página, metadatos y enlaces a archivos externos.

\<meta charset="UTF-8">: Esta etiqueta \<meta> especifica la codificación de caracteres que se está utilizando en el documento. UTF-8 es una codificación de caracteres que admite una amplia gama de caracteres, incluidos los caracteres internacionales.

\<meta http-equiv="X-UA-Compatible" content="IE=edge">: Esta etiqueta \<meta> especifica el modo de compatibilidad que el navegador debe utilizar para mostrar el documento. En este caso, se está indicando que se utilice la última versión de Internet Explorer.

\<meta name="viewport" content="width=device-width, initial-scale=1.0">: Esta etiqueta \<meta> especifica cómo se debe ajustar el contenido del documento al tamaño de la pantalla del dispositivo del usuario. En este caso, se está indicando que el ancho del contenido debe ajustarse al ancho de la pantalla del dispositivo y que la escala inicial debe ser 1.0.

\<title>JavaScript</title>': Esta etiqueta \<title> se utiliza para establecer el título del documento, que aparece en la pestaña del navegador.

\<body>: Esta etiqueta \<body> contiene todo el contenido que se muestra en la página web, como texto, imágenes y otros elementos HTML.

\<script src="01-04.Objetos.js"></script>: Esta etiqueta \<script> se utiliza para agregar JavaScript al documento HTML. El atributo src especifica la ubicación del archivo JavaScript que se va a incluir. En este caso, se está incluyendo el archivo "01-04.Objetos.js".

GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVASCRIPT/TSLeccion04