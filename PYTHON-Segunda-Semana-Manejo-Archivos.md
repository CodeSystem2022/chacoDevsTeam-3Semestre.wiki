<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>

# Archivos

**Clase manejo_archivos.py**

El código proporcionado muestra cómo abrir, escribir y cerrar un archivo en Python. Aquí está la documentación para cada línea del código:

Se utiliza un comentario de línea para indicar que se está declarando una variable.

Se utiliza un bloque "try-except-finally" para manejar cualquier excepción que se produzca durante la ejecución del código.

Dentro del bloque "try", se utiliza la función "open()" para abrir un archivo llamado "prueba.txt" en modo de escritura ("w"), lo que significa que el archivo se abrirá para escritura y si el archivo no existe, se creará uno nuevo.

Se utiliza la función "write()" en el objeto "archivo" para escribir una cadena de texto "Programamos con diferentes tipos de archivos, ahora en txt." en el archivo.

Se utiliza la función "write()" en el objeto "archivo" para escribir una cadena de texto "Con esto terminamos" en el archivo.

Se utiliza la función "write()" en el objeto "archivo" para escribir una cadena de texto que contiene varias letras en minúscula separadas por un espacio, seguida de un salto de línea (\n). Cada letra representa un modo de apertura de archivo en Python, y se explica su función en el siguiente texto.

Dentro del bloque "except", se utiliza la función "print()" para imprimir cualquier excepción que se produzca.

Dentro del bloque "finally", se utiliza la función "close()" en el objeto "archivo" para cerrar el archivo. Es importante cerrar el archivo después de terminar de trabajar con él para asegurarse de que todos los cambios se guarden y se liberen los recursos utilizados por el archivo.

En resumen, el código proporcionado muestra cómo abrir, escribir y cerrar un archivo en Python utilizando la función "open()" y la función "write()". Además, se manejan las excepciones con un bloque "try-except-finally" para asegurarse de que el archivo se cierre correctamente incluso si se produce una excepción.