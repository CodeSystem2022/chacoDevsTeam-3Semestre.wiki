<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>

# Borda Matias - `Manejo De transacciones`
##
en Python utiliza la biblioteca `psycopg2` para conectarse a una base de datos PostgreSQL y realizar una inserción de datos en una tabla llamada "persona". A continuación, se explica paso a paso el código:

1. Importar la biblioteca `psycopg2`:
   ```
   import psycopg2 as bd
   ```
   Esto importa la biblioteca `psycopg2` y la asigna al alias `bd`, que se utilizará para realizar operaciones relacionadas con la base de datos PostgreSQL.

2. Establecer la conexión a la base de datos:
   ```
   conexion = bd.connect(
       user='postgres',
       password='admin',
       host='127.0.0.1',
       port='5432',
       database='test_bd'
   )
   ```
   Este bloque de código establece la conexión a la base de datos PostgreSQL. Se especifica el nombre de usuario, contraseña, host, puerto y nombre de la base de datos a la que se desea conectar. Estos valores pueden variar dependiendo de la configuración de tu entorno.

3. Iniciar un bloque "try-except-finally" para manejar las operaciones de la base de datos:
   ```
   try:
       # Código para realizar operaciones en la base de datos
   except Exception as e:
       # Código para manejar excepciones y hacer un rollback en caso de error
   finally:
       # Código que se ejecuta siempre, independientemente de si hay una excepción o no
   ```
   Esta estructura permite controlar el flujo del programa y manejar cualquier excepción que pueda ocurrir durante las operaciones en la base de datos. El bloque "try" contiene el código que se ejecutará, el bloque "except" maneja las excepciones y el bloque "finally" contiene el código que se ejecutará siempre, independientemente de si hay una excepción o no.

4. Crear un cursor:
   ```
   cursor = conexion.cursor()
   ```
   Un cursor es un objeto que permite ejecutar consultas SQL y recuperar los resultados de la base de datos. Aquí, se crea un cursor a partir de la conexión establecida.

5. Definir la sentencia SQL de inserción y los valores a insertar:
   ```
   sentencia = "INSERT INTO persona(nombre, apellido, email) VALUES(%s, %s, %s)"
   valores = ("Marcos", "Rojo", "rojomar@gmail.com")
   ```
   Se define la sentencia SQL de inserción que indica en qué tabla y columnas se insertarán los valores. En este caso, la tabla se llama "persona" y tiene las columnas "nombre", "apellido" y "email". Los valores a insertar se especifican en la variable `valores` como una tupla.

6. Ejecutar la sentencia SQL:
   ```
   cursor.execute(sentencia, valores)
   ```
   Esta línea ejecuta la sentencia SQL de inserción utilizando el cursor creado anteriormente. Los valores especificados en `valores` se insertan en la tabla "persona".

7. Confirmar los cambios en la base de datos:
   ```
   conexion.commit()
   ```
   Después de ejecutar la sentencia SQL, se realiza un "commit" para confirmar los cambios en la base de datos. Esto asegura que los datos se guarden permanentemente.

8. Imprimir un mensaje de éxito:
   ```
   print("Termina la transaccion")
   ```
   Si no se produce ninguna excepción, se imprime este mensaje para indicar que la transacción se complet

# Giménez Ríos Tatiana - `Manejo de Transacciones con Varias sentencias `
##
Este código muestra un ejemplo de cómo interactuar con una base de datos PostgreSQL utilizando el módulo psycopg2 en Python. paso a paso lo que hace cada parte del código:

1. Importar el módulo `psycopg2` como `bd`: En esta línea, se importa el módulo `psycopg2` y se asigna el alias `bd` para facilitar su uso posterior en el código.

2. Establecer la conexión a la base de datos: Se utiliza la función `connect()` del módulo `psycopg2` para establecer una conexión con la base de datos PostgreSQL. Se proporcionan los siguientes parámetros de conexión:
   - `user='postgres'`: El nombre de usuario para acceder a la base de datos.
   - `password='admin'`: La contraseña del usuario para acceder a la base de datos.
   - `host='127.0.0.1'`: La dirección IP o el nombre del host donde se encuentra la base de datos. En este caso, se utiliza `127.0.0.1` para referirse al servidor local.
   - `port='5432'`: El número de puerto en el que el servidor PostgreSQL está escuchando las conexiones. Por defecto, el puerto de PostgreSQL es el 5432.
   - `database='test_bd'`: El nombre de la base de datos a la cual se desea conectar.

3. Establecer el autocommit en `False`: Esta línea desactiva el modo de autocommit en la conexión. Con esto, se inicia una transacción explícitamente para agrupar múltiples operaciones de base de datos.

4. Crear un cursor: Un cursor es un objeto que permite ejecutar comandos SQL en la base de datos. En esta línea, se crea un cursor utilizando el método `cursor()` de la conexión.

5. Realizar una inserción en la tabla "persona": Se define una sentencia SQL de inserción en la variable `sentencia`. Luego, se especifican los valores para los parámetros de la sentencia en la variable `valores`. En este caso, se inserta un nuevo registro con nombre "Jorge", apellido "Prol" y correo electrónico "jprol@gmail.com". A continuación, se ejecuta la sentencia utilizando el método `execute()` del cursor y se proporcionan los valores como argumentos.

6. Realizar una actualización en la tabla "persona": Se define una nueva sentencia SQL de actualización en la variable `sentencia`. Se especifican los nuevos valores para los campos "nombre", "apellido" y "email" y se utiliza la cláusula `WHERE` para actualizar el registro con `id_persona=1`. Luego, se ejecuta la sentencia utilizando el método `execute()` del cursor y se proporcionan los valores como argumentos.

7. Confirmar la transacción: Después de realizar las operaciones de inserción y actualización, se utiliza el método `commit()` en la conexión para confirmar los cambios en la base de datos. Esto cierra la transacción y guarda los cambios de manera permanente.

8. Manejo de excepciones: Se utiliza un bloque `try-except` para capturar cualquier excepción que pueda ocurrir durante la ejecución de las operaciones de base de datos. Si se produce alguna excepción, se ejecuta el bloque `except`, se realiza un rollback (deshacer los cambios realizados) utilizando el método `rollback()` en la conexión y se muestra un mensaje de error.

9. Cerrar la conexión: El bloque

# `Codigo:`
##
import psycopg2 as bd 

conexion = bd.connect(
    user='postgres',
    password='admin',
    host='127.0.0.1',
    port='5432',
    database='test_bd'
)

try:
    conexion.autocommit = False  # Esto directamente no debería estar, inicia la transacción
    cursor = conexion.cursor()

    sentencia = "INSERT INTO persona(nombre, apellido, email)VALUES(%s, %s, %s)"

    valores = ("Jorge", "Prol", "jprol@gmail.com")

    cursor.execute(sentencia, valores)

    sentencia = 'UPDATE persona SET nombre=%s, apellido=%s, email=%s WHERE id_persona=%s'

    valores = ('Juan Carlos', 'Perez', 'jcperez@mail.com', 1)

    cursor.execute(sentencia, valores)

    conexion.commit()  # Hacemos el commit manualmente, se cierra la transacción

    print("Termina la transaccion")
except Exception as e:
    conexion.rollback()
    print(f"Ocurrió un error, se hizo un rollback: {e}")
finally:
    conexion.close()

# Balbuena Nicolas - `Manejo de Transacciones con WHIT`
##
Este código muestra un ejemplo de cómo conectar y realizar operaciones en una base de datos PostgreSQL utilizando el módulo `psycopg2` en Python. A continuación, te explicaré paso a paso lo que hace este código:

1. Importa el módulo `psycopg2` bajo el alias `bd`. Este módulo es una biblioteca de Python que proporciona soporte para la conexión y operaciones con bases de datos PostgreSQL.

2. Se establece una conexión a la base de datos utilizando el método `connect()` de `psycopg2`. Los parámetros proporcionados son:

   - `user`: el nombre de usuario de la base de datos (en este caso, "postgres").
   - `password`: la contraseña del usuario de la base de datos (en este caso, "admin").
   - `host`: la dirección IP del host de la base de datos (en este caso, "127.0.0.1" se refiere a localhost).
   - `port`: el número de puerto en el que se ejecuta el servidor de la base de datos (en este caso, el valor predeterminado de PostgreSQL es "5432").
   - `database`: el nombre de la base de datos a la que se desea conectar (en este caso, "test_bd").

3. Se utiliza un bloque `try-except-finally` para manejar la ejecución de código y asegurarse de que la conexión se cierre correctamente, incluso si ocurre un error.

4. Dentro del bloque `try`, se utiliza el contexto de `with` para crear un cursor de base de datos. El cursor se utiliza para ejecutar consultas y operaciones en la base de datos.

5. Se define una sentencia de inserción SQL en la variable `sentencia` que inserta valores en la tabla "persona". La sentencia contiene marcadores de posición `%s` que se llenarán con los valores reales más adelante.

6. Los valores a insertar se definen en la variable `valores` como una tupla de tres elementos: "Alex", "Rojas" y "arojas@gmail.com".

7. Se ejecuta la sentencia de inserción utilizando el método `execute()` del cursor, pasando la sentencia y los valores como argumentos.

8. Después de la inserción, se define una sentencia de actualización SQL en la variable `sentencia` que actualiza la tabla "persona" con nuevos valores. La sentencia también contiene marcadores de posición `%s` que se llenarán con los valores reales más adelante.

9. Los nuevos valores se definen en la variable `valores` como una tupla de cuatro elementos: "Juan Carlos", "Roldan", "jcroldan@mail.com" y 1.

10. Se ejecuta la sentencia de actualización utilizando el método `execute()` del cursor, pasando la sentencia y los valores como argumentos.

11. Si ocurre algún error durante la ejecución de las operaciones anteriores, se captura la excepción en el bloque `except` y se imprime un mensaje de error. También se hace un rollback para deshacer cualquier cambio realizado en la base de datos.

12. Finalmente, en el bloque `finally`, se cierra la conexión a la base de datos utilizando el método `close()`.

13. Se imprime "Termina la transaccion" para indicar que la transacción ha finalizado correctamente.

Este código muestra cómo conectar a una base de datos PostgreSQL, insertar un registro en una tabla y luego actualizar ese registro. Puedes adaptar este ejemplo para realizar otras operaciones

# `Codigo:`
##
import psycopg2 as bd  # Esto es para poder conectarnos a Postgre

conexion = bd.connect(
    user='postgres',
    password='admin',
    host='127.0.0.1',
    port='5432',
    database='test_bd'
)

try:
    with conexion:
        with conexion.cursor() as cursor:
            sentencia = "INSERT INTO persona(nombre, apellido, email)VALUES(%s, %s, %s)"

            valores = ("Alex", "Rojas", "arojas@gmail.com")

            cursor.execute(sentencia, valores)
    

    sentencia = 'UPDATE persona SET nombre=%s, apellido=%s, email=%s WHERE id_persona=%s'

    valores = ('Juan Carlos', 'Roldan', 'jcroldan@mail.com', 1)

    cursor.execute(sentencia, valores)

    
except Exception as e:
    print(f"Ocurrió un error, se hizo un rollback: {e}")
finally:
    conexion.close()


print("Termina la transaccion")

### Direccion URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/PYTHON/Leccion04/BD