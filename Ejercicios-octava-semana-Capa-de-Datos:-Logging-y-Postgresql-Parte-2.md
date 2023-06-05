<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>

# `Juan Valladares`
Este código define una clase llamada "Persona" y realiza algunas operaciones con instancias de esa clase. Veamos el código línea por línea:

from logger_base import log: Importa un objeto log de un módulo llamado logger_base. Esto sugiere que hay un archivo separado llamado logger_base.py que contiene la configuración y la funcionalidad de registro.

La definición de la clase Persona comienza con el método __init__, que es el constructor de la clase. Acepta cuatro parámetros opcionales: id_persona, nombre, apellido y email. Estos parámetros se utilizan para inicializar los atributos de la instancia de la clase.

El método __str__ es un método especial que devuelve una representación legible de la instancia de la clase. En este caso, devuelve una cadena formateada que muestra los valores de los atributos de la persona.

A continuación, se definen los métodos getters y setters para los atributos id_persona, nombre, apellido y email. Estos métodos permiten obtener y establecer los valores de los atributos de manera controlada.

El bloque if __name__ == '__main__': se utiliza para ejecutar código cuando el archivo se ejecuta directamente, no cuando se importa como un módulo. Esto significa que el código dentro de este bloque se ejecutará solo si ejecutas directamente este archivo.

Dentro del bloque if __name__ == '__main__':, se crean instancias de la clase Persona utilizando el constructor. Se muestra el uso de los métodos getter y setter para acceder y modificar los atributos de las instancias creadas.

log.debug(persona1): Se llama al método debug del objeto log importado anteriormente para registrar información sobre la instancia de persona1.

log.debug(persona2): Se llama al método debug del objeto log para registrar información sobre la instancia de persona2.

log.debug(persona1): Se llama al método debug del objeto log para registrar información sobre la nueva instancia de persona1 con el atributo id_persona establecido.

En resumen, este código define una clase Persona con atributos y métodos para representar a una persona y utiliza un objeto de registro (log) para registrar información sobre las instancias de la clase Persona creadas.
# `CODIGO:`
    from logger_base import log


    class Persona:
    def __init__(self, id_persona=None, nombre=None, apellido=None, email=None):
        self._id_persona = id_persona
        self._nombre = nombre
        self._apellido = apellido
        self._email = email

    def __str__(self):
        return f'''
            Id Persona: {self._id_persona},
            Nombre: {self._nombre},
            Apellido: {self._apellido},
            Email: {self._email}
        '''

    # Métodos Getters and Setters
    @property
    def id_persona(self):
        return self._id_persona

    @id_persona.setter
    def id_persona(self, id_persona):
        self._id_persona = id_persona

    @property
    def nombre(self):
        return self._nombre

    @nombre.setter
    def nombre(self, nombre):
        self._nombre = nombre

    @property
    def apellido(self):
        return self._apellido

    @apellido.setter
    def apellido(self, apellido):
        self._apellido = apellido

    @property
    def email(self):
        return self._email

    @email.setter
    def email(self, email):
        self._email = email


    if __name__ == '__main__':
    persona1 = Persona(1, 'Juan', 'Perez', 'jperez@mail.com')
    log.debug(persona1)
    persona2 = Persona(nombre='Jose', apellido='Lepez', email='ljose@mail.com')
    log.debug(persona2)
    persona1 = Persona(id_persona=1)
    log.debug(persona1)

# `Alejo Hernan Gutierrez`
Este código define una clase llamada "Persona" y realiza algunas operaciones con instancias de esa clase. Veamos el código línea por línea:

from logger_base import log: Importa un objeto log de un módulo llamado logger_base. Esto sugiere que hay un archivo separado llamado logger_base.py que contiene la configuración y la funcionalidad de registro.

La definición de la clase Persona comienza con el método __init__, que es el constructor de la clase. Acepta cuatro parámetros opcionales: id_persona, nombre, apellido y email. Estos parámetros se utilizan para inicializar los atributos de la instancia de la clase.

El método __str__ es un método especial que devuelve una representación legible de la instancia de la clase. En este caso, devuelve una cadena formateada que muestra los valores de los atributos de la persona.

A continuación, se definen los métodos getters y setters para los atributos id_persona, nombre, apellido y email. Estos métodos permiten obtener y establecer los valores de los atributos de manera controlada.

El bloque if __name__ == '__main__': se utiliza para ejecutar código cuando el archivo se ejecuta directamente, no cuando se importa como un módulo. Esto significa que el código dentro de este bloque se ejecutará solo si ejecutas directamente este archivo.

Dentro del bloque if __name__ == '__main__':, se crean instancias de la clase Persona utilizando el constructor. Se muestra el uso de los métodos getter y setter para acceder y modificar los atributos de las instancias creadas.

log.debug(persona1): Se llama al método debug del objeto log importado anteriormente para registrar información sobre la instancia de persona1.

log.debug(persona2): Se llama al método debug del objeto log para registrar información sobre la instancia de persona2.

log.debug(persona1): Se llama al método debug del objeto log para registrar información sobre la nueva instancia de persona1 con el atributo id_persona establecido.

En resumen, este código define una clase Persona con atributos y métodos para representar a una persona y utiliza un objeto de registro (log) para registrar información sobre las instancias de la clase Persona creadas.
# `CODIGO:`
     #psycopg2 as db (esta es otra manera de importar)
     import psycopg2 as bd
     logger_base import log
     import sys
     class Conexion:
    _DATABASE = 'test_bd'
    _USERNAME = 'postgres'
    _PASSWORD = 'admin'
    _DB_PORT = '5432'
    _HOST = '127.0.0.1'
    _conexion = None
    _cursor = None

    @classmethod
    def obtenerConexion(cls):
        if cls._conexion is None:
            try:
                cls._conexion = bd.connect(host=cls._HOST,
                                           user=cls._USERNAME,
                                           password=cls._PASSWORD,
                                           port=cls._DB_PORT,
                                           database=cls._DATABASE)
                log.debug(f'Conexion Exitosa: {cls._conexion}')
                return cls._conexion
            except Exception as e:
                log.error(f'Ocurrio un error: {e}')
                sys.exit()
        else:
            return cls._conexion

# `Agustin Gutierrez`
Este código muestra cómo configurar y utilizar el módulo logging de Python para realizar registros (logs) de diferentes niveles de gravedad. Veamos el código línea por línea:

import logging as log: Importa el módulo logging y lo renombra como log. Esto permite utilizar log en lugar de logging para hacer referencia al módulo en el código.

Se define la configuración básica de registro utilizando el método basicConfig() del módulo log. Se establecen varios parámetros:

level=log.DEBUG: Establece el nivel de gravedad del registro en DEBUG, lo que significa que todos los mensajes de registro de nivel DEBUG y superiores se registrarán.
format='%(asctime)s:%(levelname)s[%(filename)s:%(lineno)s] %(message)s': Establece el formato del mensaje de registro. El formato utilizado es una cadena de formato que contiene información como la fecha y hora, el nivel de gravedad, el nombre del archivo y el número de línea donde se registró el mensaje, y el mensaje en sí.
datefmt='%I:%M:%S %p': Establece el formato de fecha y hora utilizado en el registro.
handlers=[log.FileHandler('capa_datos.log'), log.StreamHandler()]: Define los manejadores (handlers) que se utilizarán para manejar los registros. En este caso, se utiliza un FileHandler para escribir los registros en un archivo llamado 'capa_datos.log' y un StreamHandler para mostrar los registros en la consola.
El bloque if __name__ == "__main__": se utiliza para ejecutar código cuando el archivo se ejecuta directamente, no cuando se importa como un módulo.

Dentro del bloque if __name__ == "__main__":, se llama al método basicConfig() nuevamente, esta vez con level=log.DEBUG. Esto es redundante ya que la configuración básica ya se realizó anteriormente, pero esto demuestra que se pueden realizar múltiples configuraciones.

Se registran mensajes de registro utilizando el objeto log y diferentes niveles de gravedad (log.debug(), log.info(), log.warning(), log.error(), log.critical()). Cada mensaje se registra con el nivel correspondiente y se muestra en la consola y se escribe en el archivo 'capa_datos.log', según la configuración establecida anteriormente.

En resumen, este código configura y utiliza el módulo logging de Python para realizar registros con diferentes niveles de gravedad. Establece una configuración básica que define el nivel de gravedad, el formato de los mensajes y los manejadores utilizados para el registro. Luego, se registran mensajes de registro utilizando diferentes niveles de gravedad y se muestran en la consola y se escriben en un archivo de registro.
# `CODIGO:`
import logging as log


                #docs.python.org/3/howto/logging.html
                log.basicConfig(level=log.DEBUG,
                format='%(asctime)s:%(levelname)s[%(filename)s:%(lineno)s] %(message)s',
                datefmt='%I:%M:%S %p',
                handlers=[
                    log.FileHandler('capa_datos.log'),
                    log.StreamHandler()])


    # Llamamos una configuración básica
    if __name__ == "__main__":
    log.basicConfig(level=log.DEBUG)
    log.debug("Mensaje a nivel debug")
    log.info("Mensaje a nivel info")
    log.warning("Mensaje a nivel warning")
    log.error("Mensaje a nivel error")
    log.critical("Mensaje a nivel critical")

# `Natalia Gutierrez`
Este código define una clase llamada PersonaDAO que representa un objeto de acceso a datos (Data Access Object) para la entidad Persona. La clase contiene algunas consultas SQL predefinidas que se utilizan para realizar operaciones CRUD (Create, Read, Update, Delete) en una base de datos relacionada con la entidad Persona. Veamos el código línea por línea:

La definición de la clase PersonaDAO comienza. La clase no tiene ningún método o atributo definido en este fragmento de código, pero contiene una documentación de clase que explica el significado de DAO y los diferentes aspectos del CRUD.

_SELECCIONAR = 'SELECT * FROM persona ORDER BY id_persona': Esta variable de clase almacena una consulta SQL que selecciona todas las columnas de la tabla persona y las ordena por la columna id_persona.

_INSERTAR = 'INSERT INTO persona(nombre, apellido, email) VALUES (%s, %s, %s': Esta variable de clase almacena una consulta SQL para insertar una nueva fila en la tabla persona. Utiliza parámetros de marcador de posición %s para los valores de nombre, apellido y email.

_ACTUALIZAR = 'UPDATE persona SET nombre=%s, apellido=%s, email=%s WHERE id_persona=%s': Esta variable de clase almacena una consulta SQL para actualizar una fila existente en la tabla persona. Utiliza parámetros de marcador de posición %s para los nuevos valores de nombre, apellido, email y el valor de id_persona para identificar la fila que se actualizará.

_ELIMINAR = 'DELETE FROM persona WHERE id_persona=%s': Esta variable de clase almacena una consulta SQL para eliminar una fila de la tabla persona utilizando el valor de id_persona para identificar la fila que se eliminará.

En resumen, esta clase PersonaDAO define consultas SQL predefinidas que se utilizan para realizar operaciones CRUD en una tabla llamada persona en una base de datos. Estas consultas proporcionan una base para interactuar con la base de datos y realizar operaciones comunes como seleccionar todas las personas, insertar una nueva persona, actualizar los datos de una persona existente y eliminar una persona.
# `CODIGO:`
    class PersonaDAO:
    """DAO significa: Data Access Object
    CRUD significa:
                    Create -> Insertar
                    Read -> Seleccionar
                    Update -> Actualizar
                    Delete -> Eliminar
    """
    _SELECCIONAR = 'SELECT * FROM persona ORDER BY id_persona'
    _INSERTAR = 'INSERT INTO persona(nombre, apellido, email) VALUES (%s, %s, %s'
    _ACTUALIZAR = 'UPDATE persona SET nombre=%s, apellido=%s, email=%s WHERE id_persona=%s'
    _ELIMINAR = 'DELETE FROM persona WHERE id_persona=%s'
