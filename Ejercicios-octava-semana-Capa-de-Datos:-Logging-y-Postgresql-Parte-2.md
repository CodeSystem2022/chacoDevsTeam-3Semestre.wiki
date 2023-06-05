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
# `CODIGO:`
