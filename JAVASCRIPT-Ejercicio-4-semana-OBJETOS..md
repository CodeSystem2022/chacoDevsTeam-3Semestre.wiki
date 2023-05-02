<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

# Objetos, introducción y métodos en JavaScrip.
## **Balbuena, Fernando Nicolas.**


# Diferentes formas de crear un Objeto.
## **Gutierrez, René Agustin.**

# Cómo acceder a las propiedades de los Objetos.
## **Valdez, Carlos Federico.**

# Agregar y eliminar propiedades de los Objetos
## **Gutierrez, Alejo Hernan.**
El código proporcionado es Javascript y parece estar manipulando un objeto "persona". A continuación, se describe lo que hace cada línea:

1.persona.apellido = 'Betancud';: Esta línea agrega o cambia la propiedad "apellido" del objeto "persona" a "Betancud". La sintaxis objeto.propiedad = valor se utiliza en JavaScript para agregar o modificar dinámicamente las propiedades de un objeto.

2.delete persona.apellido;: Esta línea elimina la propiedad "apellido" del objeto "persona". La sintaxis delete objeto.propiedad se utiliza en JavaScript para eliminar una propiedad de un objeto.

3.console.log(persona);: Esta línea muestra el objeto "persona" en la consola del navegador o en el entorno de ejecución de JavaScript que se esté utilizando.

En resumen, este código agrega o cambia la propiedad "apellido" del objeto "persona" a "Betancud" y luego elimina esta propiedad del objeto. El resultado final se muestra en la consola.

# Creamos logs
## **Valladares, Juan Ignacio.**



# Distintas formas de imprimir un Objeto con: Object.values()  y JSON.stringify()
## **Giménez Ríos, Tatiana Tamara.**
El código proporcionado es JavaScript y muestra diferentes formas de imprimir un objeto "persona". A continuación, se describe lo que hace cada parte del código:

1.console.log('Distintas formas de imprimir un objeto: forma 1');: Muestra un mensaje en la consola del navegador o en el entorno de ejecución de JavaScript que se esté utilizando para indicar que se mostrará la forma 1 de imprimir un objeto.

2.console.log(persona.nombre+','+persona.apellido);: Concatena las propiedades "nombre" y "apellido" del objeto "persona" con una coma y lo muestra en la consola. Esta es la forma más sencilla de imprimir un objeto, pero solo funciona si conocemos de antemano las propiedades que tiene el objeto.

3.console.log('Distintas formas de imprimir un objeto: forma 2');: Muestra un mensaje en la consola para indicar que se mostrará la forma 2 de imprimir un objeto.

4.for(nombrePropiedad in persona){ console.log(persona[nombrePropiedad]); }: Este ciclo for in recorre todas las propiedades del objeto "persona" y muestra su valor en la consola. La sintaxis objeto[propiedad] se utiliza para acceder a la propiedad del objeto.

5.console.log('Distintas formas de imprimir un objeto: forma 3');: Muestra un mensaje en la consola para indicar que se mostrará la forma 3 de imprimir un objeto.

6.let personaArray = Object.values(persona); console.log(personaArray);: Este código utiliza el método Object.values() para obtener un array con los valores de todas las propiedades del objeto "persona". Luego, muestra el array en la consola.

7.console.log('Distintas formas de imprimir un objeto: forma 4');: Muestra un mensaje en la consola para indicar que se mostrará la forma 4 de imprimir un objeto.

8.let personaString = JSON.stringify(persona); console.log(personaString);: Este código utiliza el método JSON.stringify() para convertir el objeto "persona" a una cadena de texto en formato JSON. Luego, muestra la cadena de texto en la consola.

En resumen, este código muestra diferentes formas de imprimir un objeto "persona", desde la forma más sencilla concatenando las propiedades, hasta la utilización de métodos de JavaScript como Object.values() y JSON.stringify()