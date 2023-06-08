<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>

# Capa de Datos Parte 3
## Gutierrez, Agustin Rene
### ClassMethod: seleccionar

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






