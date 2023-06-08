<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>

# Capa de Datos Parte 3
## Gutierrez, Agustin Rene
### Clase: persona_dao.py
#### ClassMethod: seleccionar

En esta documentación, se especifica que el método seleccionar es un método de clase que realiza una selección de registros utilizando una conexión y un cursor obtenidos de la clase Conexion. Luego, el método ejecuta una consulta utilizando el atributo _SELECCIONAR de la clase actual (cls) y recupera todos los registros utilizando el método fetchall() del cursor.

Después, se crea una lista vacía llamada personas para almacenar los objetos Persona. Luego, se itera sobre los registros obtenidos y se crea un objeto Persona para cada registro utilizando los valores de las posiciones [0], [1], [2] y [3]. Estos valores representan los diferentes campos de cada registro.

Finalmente, se agrega cada objeto Persona a la lista personas y se retorna la lista completa.

Recuerda que esta documentación asume que hay definiciones adecuadas para la clase Persona y la clase Conexion, incluyendo los métodos obtenerConexion() y obtenerCursor().

#### Codigo:

    @classmethod 
    def seleccionar(cls):
        with Conexion.obtenerConexion():
           with Conexion.obtenerCursor() as cursor:
               cursor.execute(cls._SELECCIONAR)
               registros = cursor.fetchall()
               personas = []  # creamos una lista
               for registro in registros:
                   persona = Persona(registro[0], registro[1], registro[2], registro[3])
                   personas.append(persona)
               return personas
#### Prueba:
Este código verifica si el archivo actual es el archivo principal que se está ejecutando. Si es así, ejecuta el bloque de código dentro del condicional if.

El código realiza las siguientes acciones:

Llama al método seleccionar() de la clase PersonaDAO para obtener una lista de objetos Persona.
Itera sobre la lista de personas.
Para cada persona en la lista, registra la información de depuración (debug) de la persona utilizando el objeto log.
Ten en cuenta que la documentación proporcionada asume la existencia de una instancia del objeto log y una implementación adecuada de las clases PersonaDAO y Persona en el código o en otros archivos. Asegúrate de proporcionar definiciones y detalles adicionales en tu código para una documentación más completa y precisa.

#### Codigo:

    if __name__ == '__main__':
    # Seleccionar objetos
    personas = PersonaDAO.seleccionar()
    for persona in personas:
        log.debug(persona)





