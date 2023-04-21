<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>

# Archivos

### **Clase manejo_archivos.py**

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

### **Clase leer_archivos.py**

El código proporcionado muestra cómo abrir y leer un archivo en Python utilizando la función "open()" y la función "readline()". Aquí está la documentación para cada línea del código:

Se utiliza la función "open()" para abrir un archivo llamado "prueba.txt" en modo de lectura ("r"), lo que significa que el archivo se abrirá para lectura y si el archivo no existe, se producirá un error.

La opción "encoding" se utiliza para especificar la codificación del archivo. En este caso, se utiliza "utf8" para indicar que el archivo está codificado en UTF-8.

Se asigna el objeto de archivo abierto a la variable "archivo".

Se utiliza la función "readline()" en el objeto "archivo" para leer la siguiente línea del archivo y se imprime en la consola.

El programa finaliza.

En resumen, el código proporcionado muestra cómo abrir y leer un archivo en modo de lectura en Python utilizando la función "open()" y la función "readline()". La opción "encoding" se utiliza para especificar la codificación del archivo y se imprime una línea del archivo utilizando la función "readline()".

### **Clase archivos_con_with.py**

El código proporcionado muestra cómo usar el manejo de contexto en Python para abrir y leer un archivo. Aquí está la documentación para cada línea del código:

Se importa la clase "ManejoArchivos" desde el módulo "ManejoArchivos". Esto supone que la clase "ManejoArchivos" se define en el archivo "ManejoArchivos.py".

Se utiliza la sintaxis del manejo de contexto "with" para abrir el archivo "prueba.txt" en modo de lectura ("r") y se especifica la codificación "utf8". La variable "archivo" se asigna automáticamente al objeto de archivo abierto.

Se utiliza la función "read()" en el objeto "archivo" para leer el contenido del archivo y se imprime en la consola.

Se cierra automáticamente el archivo al salir del bloque "with" debido al método "exit" de la clase "ManejoArchivos".

Se utiliza la clase "ManejoArchivos" para abrir y leer el archivo "prueba.txt" dentro de un bloque "with". La clase "ManejoArchivos" implementa los métodos especiales "enter" y "exit" para el manejo de contexto. El método "enter" abre el archivo y devuelve un objeto de archivo abierto, que se asigna automáticamente a la variable "archivo". El método "exit" cierra el archivo cuando se sale del bloque "with".

Se utiliza la función "read()" en el objeto "archivo" para leer el contenido del archivo y se imprime en la consola.

En resumen, el código proporcionado muestra cómo abrir y leer un archivo usando el manejo de contexto en Python utilizando la sintaxis "with". El manejo de contexto simplifica el manejo de archivos, ya que se encarga automáticamente de abrir y cerrar el archivo. La clase "ManejoArchivos" implementa los métodos "enter" y "exit" para el manejo de contexto.

### **ManejoArchivos.py**

Este es un ejemplo de una clase en Python llamada "ManejoArchivos" que implementa los métodos de contexto "enter" y "exit". El método "init" se utiliza para inicializar la clase y tomar el nombre del archivo que se va a manipular.

El método "enter" se utiliza para obtener el recurso del archivo y asegurarse de que esté disponible para su uso. Este método se llama automáticamente al entrar en el contexto "with", y devuelve el objeto de archivo abierto para su uso. En este caso, el archivo se abre en modo lectura ('r') con codificación UTF-8.

El método "exit" se utiliza para cerrar el recurso del archivo y liberar cualquier recurso que se haya utilizado en el proceso de manejo de archivos. Este método se llama automáticamente al salir del contexto "with", y se asegura de cerrar el archivo correctamente. Si se produjo alguna excepción, se captura y se maneja adecuadamente antes de cerrar el archivo.

En resumen, la clase "ManejoArchivos" proporciona una forma segura y eficiente de manejar archivos en Python, utilizando el protocolo de contexto "with".

GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/PYTHON/Archivos/Leccion02