<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>


# Clase 5 Registros con Postgresql y Python
## Uso de with y psycopg2 y Función fetchone en psycopg2
### Espinola Renzo

#### Clase: prueba_bd.py

El código proporcionado muestra una forma de conectarse a una base de datos PostgreSQL utilizando el módulo psycopg2. A continuación se detalla su funcionalidad:

Importar módulo:

El código importa el módulo psycopg2, que es necesario para establecer la conexión con la base de datos PostgreSQL.
Establecer conexión a la base de datos:

Se utiliza la función connect() de psycopg2 para establecer la conexión a la base de datos PostgreSQL.
Se proporcionan los parámetros de conexión, como el nombre de usuario (user), contraseña (password), host (host), puerto (port) y nombre de la base de datos (database).
Estos parámetros deben ajustarse según la configuración de la base de datos a la que se desea conectar.
Realizar consulta a la base de datos:

Se utiliza un bloque try-except-finally para manejar la ejecución de la consulta y asegurar que la conexión se cierre correctamente, incluso en caso de error.
Dentro del bloque with conexion, se utiliza un objeto cursor para ejecutar comandos SQL en la base de datos.
Se define una sentencia SQL con un placeholder (%s) para un parámetro que será proporcionado por el usuario.
Se solicita al usuario que ingrese un valor para id_persona.
Luego, se ejecuta la sentencia SQL mediante el método execute(), pasando el valor ingresado por el usuario como un parámetro.
Se utiliza el método fetchone() para recuperar el primer registro devuelto por la consulta.
El resultado se almacena en la variable registros.
Finalmente, se imprime el valor de registros.
Manejo de excepciones:

En caso de que se produzca una excepción durante la ejecución de la consulta, se captura la excepción y se imprime un mensaje de error específico.
La variable e contiene la información sobre la excepción ocurrida.
Cierre de la conexión:

En el bloque finally, se cierra la conexión utilizando el método close().
En resumen, el código muestra cómo establecer una conexión a una base de datos PostgreSQL utilizando psycopg2, ejecutar una consulta SQL parametrizada y recuperar el resultado de la consulta. Asegura que la conexión se cierre correctamente y maneja posibles excepciones durante el proceso.

## Uso de Función fechall en psycopg2 Parte 1 y 2
### Balbuena, Fernando Nicolas

#### Clase: v_registros.py

El código proporcionado muestra una forma de conectarse a una base de datos PostgreSQL utilizando el módulo psycopg2 y realizar una consulta con múltiples valores utilizando el operador IN. A continuación se detalla su funcionalidad:

Importar módulo:

El código importa el módulo psycopg2, que es necesario para establecer la conexión con la base de datos PostgreSQL.
Establecer conexión a la base de datos:

Se utiliza la función connect() de psycopg2 para establecer la conexión a la base de datos PostgreSQL.
Se proporcionan los parámetros de conexión, como el nombre de usuario (user), contraseña (password), host (host), puerto (port) y nombre de la base de datos (database).
Estos parámetros deben ajustarse según la configuración de la base de datos a la que se desea conectar.
Realizar consulta a la base de datos:

Se utiliza un bloque try-except-finally para manejar la ejecución de la consulta y asegurar que la conexión se cierre correctamente, incluso en caso de error.
Dentro del bloque with conexion, se utiliza un objeto cursor para ejecutar comandos SQL en la base de datos.
Se define una sentencia SQL con un placeholder (%s) para un parámetro que será proporcionado por el usuario.
Se solicita al usuario que ingrese los valores de id_persona separados por coma.
Los valores ingresados se convierten en una lista utilizando el método split(',').
Luego, se utiliza la función tuple() para convertir la lista en una tupla.
La tupla se coloca dentro de otra tupla para asegurar que sea reconocida como un solo parámetro por el método execute().
Se ejecuta la sentencia SQL mediante el método execute(), pasando la tupla de valores como un parámetro.
Se utiliza el método fetchall() para recuperar todos los registros devueltos por la consulta.
Los registros se almacenan en la variable registros.
Finalmente, se itera sobre los registros e imprime cada uno de ellos.
Manejo de excepciones:

En caso de que se produzca una excepción durante la ejecución de la consulta, se captura la excepción y se imprime un mensaje de error específico.
La variable e contiene la información sobre la excepción ocurrida.
Cierre de la conexión:

En el bloque finally, se cierra la conexión utilizando el método close().
En resumen, el código muestra cómo establecer una conexión a una base de datos PostgreSQL utilizando psycopg2, ejecutar una consulta SQL parametrizada con múltiples valores y recuperar los resultados de la consulta. Asegura que la conexión se cierre correctamente y maneja posibles excepciones durante el proceso.

## Insertar un registro con psycopg2
### Gutiérrez, René Agustín

#### Clase: i_registros.py

El código proporcionado muestra cómo insertar datos en una tabla de una base de datos PostgreSQL utilizando el módulo psycopg2. A continuación se detalla su funcionalidad:

Importar módulo:

El código importa el módulo psycopg2, que es necesario para establecer la conexión con la base de datos PostgreSQL.
Establecer conexión a la base de datos:

Se utiliza la función connect() de psycopg2 para establecer la conexión a la base de datos PostgreSQL.
Se proporcionan los parámetros de conexión, como el nombre de usuario (user), contraseña (password), host (host), puerto (port) y nombre de la base de datos (database).
Estos parámetros deben ajustarse según la configuración de la base de datos a la que se desea conectar.
Realizar inserción de datos en la base de datos:

Se utiliza un bloque try-except-finally para manejar la ejecución de la inserción y asegurar que la conexión se cierre correctamente, incluso en caso de error.
Dentro del bloque with conexion, se utiliza un objeto cursor para ejecutar comandos SQL en la base de datos.
Se define una sentencia SQL de inserción con placeholders (%s) para los valores que se insertarán en la tabla.
Se crea una tupla llamada valores que contiene los valores a insertar en la tabla.
Se ejecuta la sentencia SQL mediante el método execute(), pasando la sentencia y los valores como parámetros.
La inserción se realiza de manera segura y evita ataques de inyección de SQL gracias al uso de placeholders.
La variable registros_insertados almacena el número de registros afectados por la inserción.
Se imprime el número de registros insertados.
Manejo de excepciones:

En caso de que se produzca una excepción durante la ejecución de la inserción, se captura la excepción y se imprime un mensaje de error específico.
La variable e contiene la información sobre la excepción ocurrida.
Cierre de la conexión:

En el bloque finally, se cierra la conexión utilizando el método close().
En resumen, el código muestra cómo establecer una conexión a una base de datos PostgreSQL utilizando psycopg2, ejecutar una sentencia SQL de inserción de datos en una tabla y obtener el número de registros insertados. Asegura que la conexión se cierre correctamente y maneja posibles excepciones durante el proceso.

## Modificar un registros
### Valladares, Juan Ignacio

#### Clase: actualizar_registro.py

El código proporcionado muestra cómo actualizar registros en una tabla de una base de datos PostgreSQL utilizando el módulo psycopg2. A continuación se detalla su funcionalidad:

Importar módulo:

El código importa el módulo psycopg2, que es necesario para establecer la conexión con la base de datos PostgreSQL.
Establecer conexión a la base de datos:

Se utiliza la función connect() de psycopg2 para establecer la conexión a la base de datos PostgreSQL.
Se proporcionan los parámetros de conexión, como el nombre de usuario (user), contraseña (password), host (host), puerto (port) y nombre de la base de datos (database).
Estos parámetros deben ajustarse según la configuración de la base de datos a la que se desea conectar.
Realizar actualización de registros en la base de datos:

Se utiliza un bloque try-except-finally para manejar la ejecución de la actualización y asegurar que la conexión se cierre correctamente, incluso en caso de error.
Dentro del bloque with conexion, se utiliza un objeto cursor para ejecutar comandos SQL en la base de datos.
Se define una sentencia SQL de actualización con placeholders (%s) para los valores que se actualizarán en la tabla.
Se crea una tupla llamada valores que contiene los valores actualizados para los campos nombre, apellido, email y id_persona.
Se ejecuta la sentencia SQL mediante el método execute(), pasando la sentencia y los valores como parámetros.
La actualización se realiza de manera segura y evita ataques de inyección de SQL gracias al uso de placeholders.
La variable registros_actualizados almacena el número de registros afectados por la actualización.
Se imprime el número de registros actualizados.
Manejo de excepciones:

En caso de que se produzca una excepción durante la ejecución de la actualización, se captura la excepción y se imprime un mensaje de error específico.
La variable e contiene la información sobre la excepción ocurrida.
Cierre de la conexión:

En el bloque finally, se cierra la conexión utilizando el método close().
En resumen, el código muestra cómo establecer una conexión a una base de datos PostgreSQL utilizando psycopg2, ejecutar una sentencia SQL de actualización de registros en una tabla y obtener el número de registros actualizados. Asegura que la conexión se cierre correctamente y maneja posibles excepciones durante el proceso.

## Modificar varios registros
### Gimenez Rios, Tatiana Tamara
#### Clase: actualizar_varios_reg.py

El código proporcionado muestra cómo actualizar varios registros en una tabla de una base de datos PostgreSQL utilizando el módulo psycopg2. A continuación se detalla su funcionalidad:

Importar módulo:

El código importa el módulo psycopg2, que es necesario para establecer la conexión con la base de datos PostgreSQL.
Establecer conexión a la base de datos:

Se utiliza la función connect() de psycopg2 para establecer la conexión a la base de datos PostgreSQL.
Se proporcionan los parámetros de conexión, como el nombre de usuario (user), contraseña (password), host (host), puerto (port) y nombre de la base de datos (database).
Estos parámetros deben ajustarse según la configuración de la base de datos a la que se desea conectar.
Realizar actualización de varios registros en la base de datos:

Se utiliza un bloque try-except-finally para manejar la ejecución de la actualización y asegurar que la conexión se cierre correctamente, incluso en caso de error.
Dentro del bloque with conexion, se utiliza un objeto cursor para ejecutar comandos SQL en la base de datos.
Se define una sentencia SQL de actualización con placeholders (%s) para los valores que se actualizarán en la tabla.
Se crea una tupla llamada valores que contiene múltiples tuplas, donde cada tupla representa los valores actualizados para un registro específico. Cada tupla interna contiene los valores para los campos nombre, apellido, email y id_persona.
Se ejecuta la sentencia SQL para múltiples registros mediante el método executemany(), pasando la sentencia y los valores como parámetros.
La actualización se realiza de manera segura y evita ataques de inyección de SQL gracias al uso de placeholders y al ejecutar múltiples registros en una sola operación.
La variable registros_actualizados almacena el número de registros afectados por la actualización.
Se imprime el número de registros actualizados.
Manejo de excepciones:

En caso de que se produzca una excepción durante la ejecución de la actualización, se captura la excepción y se imprime un mensaje de error específico.
La variable e contiene la información sobre la excepción ocurrida.
Cierre de la conexión:

En el bloque finally, se cierra la conexión utilizando el método close().
En resumen, el código muestra cómo establecer una conexión a una base de datos PostgreSQL utilizando psycopg2, ejecutar una sentencia SQL de actualización para múltiples registros en una tabla y obtener el número de registros actualizados. Asegura que la conexión se cierre correctamente y maneja posibles excepciones durante el proceso.

## Borrar un registro
### Valdez, Carlos Federico
#### Clase: delete_registro.py

El código proporcionado muestra cómo eliminar un registro de una tabla en una base de datos PostgreSQL utilizando el módulo psycopg2. A continuación se detalla su funcionalidad:

Importar el módulo:

El código importa el módulo psycopg2, necesario para establecer la conexión con la base de datos PostgreSQL.
Establecer conexión a la base de datos:

Se utiliza la función connect() de psycopg2 para establecer la conexión a la base de datos PostgreSQL.
Se proporcionan los parámetros de conexión, como el nombre de usuario (user), contraseña (password), host (host), puerto (port) y nombre de la base de datos (database).
Estos parámetros deben ajustarse según la configuración de la base de datos a la que se desea conectar.
Realizar la eliminación de un registro en la base de datos:

Se utiliza un bloque try-except-finally para manejar la ejecución de la eliminación y asegurar que la conexión se cierre correctamente, incluso en caso de error.
Dentro del bloque with conexion, se utiliza un objeto cursor para ejecutar comandos SQL en la base de datos.
Se define una sentencia SQL de eliminación con un placeholder (%s) para el valor del id_persona que se eliminará.
Se solicita al usuario que ingrese el número de registro que se desea eliminar.
Se crea una tupla llamada valores que contiene el valor ingresado por el usuario. La coma al final asegura que sea una tupla y no un solo valor.
Se ejecuta la sentencia SQL de eliminación mediante el método execute(), pasando la sentencia y los valores como parámetros.
La eliminación se realiza de manera segura y evita ataques de inyección de SQL gracias al uso de un placeholder y la ejecución de un solo registro.
La variable registros_eliminados almacena el número de registros afectados por la eliminación.
Se imprime el número de registros eliminados.
Manejo de excepciones:

En caso de que se produzca una excepción durante la ejecución de la eliminación, se captura la excepción y se imprime un mensaje de error específico.
La variable e contiene la información sobre la excepción ocurrida.
Cierre de la conexión:

En el bloque finally, se cierra la conexión utilizando el método close().
En resumen, el código muestra cómo establecer una conexión a una base de datos PostgreSQL utilizando psycopg2, ejecutar una sentencia SQL de eliminación de un registro en una tabla y obtener el número de registros eliminados. Asegura que la conexión se cierre correctamente y maneja posibles excepciones durante el proceso.

## Insertar varios registros
### Ivan, Matias
#### Clase: i_v_registros.py

El código proporcionado se conecta a una base de datos PostgreSQL utilizando la biblioteca psycopg2 y realiza una inserción múltiple de registros en la tabla "persona". Aquí está la documentación de cada parte del código:

Importar el módulo psycopg2:

import psycopg2 importa el módulo necesario para conectarse a PostgreSQL utilizando Python.
Establecer la conexión a la base de datos:

conexion = psycopg2.connect(...) crea una conexión a la base de datos PostgreSQL. Los parámetros utilizados son: usuario ('user'), contraseña ('password'), host, puerto y nombre de la base de datos ('database').
Iniciar el bloque try-except-finally:

try: inicia el bloque de código donde se realizará la operación principal.
except Exception as e: captura cualquier excepción que se produzca durante la ejecución del bloque de código y la asigna a la variable e.
finally: indica un bloque de código que se ejecutará siempre, independientemente de si se produjo una excepción o no.
Ejecutar la inserción múltiple de registros:

with conexion: utiliza un contexto para asegurarse de que se realice correctamente la transacción en la base de datos.
with conexion.cursor() as cursor: crea un cursor para ejecutar comandos SQL en la base de datos.
sentencia = 'INSERT INTO persona (nombre, apellido, email) VALUES (%s, %s, %s)' define la sentencia SQL de inserción con tres marcadores de posición (%s) para los valores.
valores = (...) es una tupla de tuplas que contiene los valores de los registros a insertar.
cursor.executemany(sentencia, valores) ejecuta la sentencia SQL varias veces, una para cada conjunto de valores en la tupla de tuplas.
registros_insertados = cursor.rowcount obtiene el número de registros insertados exitosamente.
print(f"Los registros insertados son: {registros_insertados}") muestra el número de registros insertados.
Manejo de excepciones y cierre de la conexión:

except Exception as e: captura cualquier excepción que se produzca durante la ejecución del bloque try y la muestra en pantalla.
finally: asegura que la conexión a la base de datos se cierre correctamente, independientemente de si se produjo una excepción o no.
Espero que esta documentación te sea útil para comprender el código.

## Borrar varios registros
### Ivan, Matias
#### Clase: i_v_registros.py

El código proporcionado utiliza la biblioteca psycopg2 para conectarse a una base de datos PostgreSQL y ejecutar una sentencia de eliminación de registros en la tabla "persona". Aquí está la documentación del código:

Importar el módulo psycopg2:

import psycopg2 importa el módulo necesario para conectarse a PostgreSQL utilizando Python.
Establecer la conexión a la base de datos:

conexion = psycopg2.connect(...) crea una conexión a la base de datos PostgreSQL. Los parámetros utilizados son: usuario ('user'), contraseña ('password'), host, puerto y nombre de la base de datos ('database').
Iniciar el bloque try-except-finally:

try: inicia el bloque de código donde se realizará la operación principal.
except Exception as e: captura cualquier excepción que se produzca durante la ejecución del bloque de código y la asigna a la variable e.
finally: indica un bloque de código que se ejecutará siempre, independientemente de si se produjo una excepción o no.
Ejecutar la sentencia de eliminación de registros:

with conexion: utiliza un contexto para asegurarse de que se realice correctamente la transacción en la base de datos.
with conexion.cursor() as cursor: crea un cursor para ejecutar comandos SQL en la base de datos.
sentencia = "DELETE FROM persona WHERE id_persona IN %s" define la sentencia SQL de eliminación utilizando el operador IN con un marcador de posición (%s) para los valores.
entrada = input("Digite los numeros de registros a eliminar (separados por coma): ") solicita al usuario que ingrese los números de registro separados por coma que se eliminarán.
valores = (tuple(entrada.split(",")),) convierte la entrada en una tupla de valores para usar en la sentencia SQL.
cursor.execute(sentencia, valores) ejecuta la sentencia SQL con los valores proporcionados.
registros_eliminados = cursor.rowcount obtiene el número de registros eliminados exitosamente.
print(f"Los registros eliminados son: {registros_eliminados}") muestra el número de registros eliminados.
Manejo de excepciones y cierre de la conexión:

except Exception as e: captura cualquier excepción que se produzca durante la ejecución del bloque try y la muestra en pantalla.
finally: asegura que la conexión a la base de datos se cierre correctamente, independientemente de si se produjo una excepción o no.
Espero que esta documentación te sea útil para comprender el código.

GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/PYTHON/Leccion04/BD
