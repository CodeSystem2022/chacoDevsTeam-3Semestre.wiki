<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

# Objetos, introducción y métodos en JavaScrip.
## Script 01-04.Objetos.js
El código presentado es una mezcla de conceptos básicos de JavaScript relacionados con variables, objetos, ciclos y métodos de impresión de objetos.
*La primera línea declara la variable "x" y le asigna el valor numérico 10.
*La segunda línea intenta acceder a la propiedad "length" de la variable "x", lo cual no es posible porque "x" es un número y no tiene dicha propiedad. Esto generará un error en la consola.
*La tercera línea imprime el string "Tipos Primitivos" en la consola.

*A partir de la cuarta línea, se crea un objeto llamado "persona" con diferentes propiedades como "nombre", "apellido", "email" y "edad". Además, tiene un método llamado "nombreCompleto" que devuelve la concatenación del nombre y apellido.
*Las líneas siguientes imprimen las diferentes propiedades de la persona, incluyendo el resultado del método "nombreCompleto".
*La línea 15 imprime el apellido de la persona utilizando corchetes, que es una forma alternativa de acceder a las propiedades de un objeto.

*La sección "Creamos un nuevo objeto" declara un segundo objeto "persona2" utilizando la sintaxis "new Object()" y le asigna diferentes propiedades.
*El bucle "for in" itera sobre todas las propiedades del objeto "persona" e imprime tanto el nombre de la propiedad como su valor.

*La sección "cambiamos y eliminamos un error" cambia dinámicamente el valor de la propiedad "apellida" (escrito con una "d" en vez de una "l" en la declaración original) y luego la elimina utilizando el operador "delete".

*Las secciones siguientes presentan diferentes formas de imprimir el objeto "persona", incluyendo concatenación de strings, iteración con "for in", uso de "Object.values()" y el método "JSON.stringify()".

En resumen, este código es un ejemplo básico de cómo trabajar con variables, objetos y métodos en JavaScript.


GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVASCRIPT/TSLeccion04