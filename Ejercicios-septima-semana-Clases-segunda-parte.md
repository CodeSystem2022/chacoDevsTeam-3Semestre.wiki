<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

# Documentación
El código proporcionado es una implementación en JavaScript de una clase Persona y una subclase Empleado. La clase Persona tiene dos propiedades: nombre y apellido, y un método nombreCompleto() que devuelve el nombre completo de la persona. La subclase Empleado hereda de la clase Persona y agrega una propiedad departamento y un método nombreCompleto() que devuelve el nombre completo del empleado seguido del departamento. También hay una función Persona3 que crea objetos de persona con propiedades nombre, apellido y email, y un método nombreCompleto() que devuelve el nombre completo de la persona.El código crea instancias de las clases Persona y Empleado y llama a sus métodos y propiedades. También hay una instancia de la función Persona3 que crea un objeto de persona y llama a su método nombreCompleto().

# Paso a paso
1.	Se define la clase Persona con un constructor que toma dos parámetros: nombre y apellido. Dentro del constructor, se asignan los valores de nombre y apellido a las propiedades _nombre y _apellido, respectivamente.
2.	Se define un getter y un setter para la propiedad nombre. El getter devuelve el valor de la propiedad _nombre, y el setter asigna el valor del parámetro nombre a la propiedad _nombre.
3.	Se define un getter y un setter para la propiedad apellido. El getter devuelve el valor de la propiedad _apellido, y el setter asigna el valor del parámetro apellido a la propiedad _apellido.
4.	Se define un método nombreCompleto() que devuelve el nombre completo de la persona concatenando las propiedades _nombre y _apellido.
5.	Se sobrescribe el método toString() de la clase Object para que devuelva el resultado del método nombreCompleto().
6.	Se crea una instancia de la clase Persona con los valores 'Martin' y 'Perez' para los parámetros nombre y apellido, respectivamente. Se llama al getter apellido y se imprime su valor. Luego se imprime el objeto completo. Se crea otra instancia de la clase Persona con los mismos valores y se llama al getter apellido y se imprime su valor.
7.	Se define la subclase Empleado que hereda de la clase Persona. El constructor toma tres parámetros: nombre, apellido y departamento. Dentro del constructor, se llama al constructor de la clase Persona con los parámetros nombre y apellido, y se asigna el valor del parámetro departamento a la propiedad _departamento.
8.	Se define un getter y un setter para la propiedad departamento. El getter devuelve el valor de la propiedad _departamento, y el setter asigna el valor del parámetro departamento a la propiedad _departamento.
9.	Se sobrescribe el método nombreCompleto() de la clase Persona para que devuelva el nombre completo del empleado seguido del departamento.
10.	Se crea una instancia de la clase Empleado con los valores 'Maria', 'Gimenez' y 'Sistemas' para los parámetros nombre, apellido y departamento, respectivamente. Se imprime el objeto completo y se llama al método nombreCompleto().
11.	Se define la función Persona3 que toma tres parámetros: nombre, apellido y email. Dentro de la función, se asignan los valores de nombre, apellido y email a las propiedades nombre, apellido y email, respectivamente. También se define un método nombreCompleto() que devuelve el nombre completo de la persona concatenando las propiedades nombre y apellido.
12.	Se crea una instancia de la función Persona3 con los valores 'Leo', 'Lopes' y 'lopezl@gmail.com' para los parámetros nombre, apellido y email, respectivamente. Se modifica la propiedad nombre y se imprime el objeto completo. Se llama al método nombreCompleto(). Se crea otra instancia de la función Persona3 con los valores 'Laura', 'contrera' y 'contrera@gmail.com' para los parámetros nombre, apellido y email, respectivamente. Se imprime el objeto completo y se llama al método nombreCompleto().
13.	Se llama al método toString() de una instancia de la clase Empleado y se imprime el resultado. Se llama al método toString() de una instancia de la clase Persona y se imprime el resultado.

