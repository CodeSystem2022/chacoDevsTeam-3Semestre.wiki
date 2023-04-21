<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641407-a9d5d1ae-b0e5-4708-b71c-63ad51ce4089.png"> 
</p>

# Excepciones

Este código en Python maneja la entrada de dos números, realiza una operación aritmética (división) y maneja excepciones en caso de errores.

Aquí está la documentación del código:

## **Clase manejo_excepciones.py**

from NumerosIgualesException import NumerosIgualesException

Importamos la clase NumerosIgualesException de un módulo llamado NumerosIgualesException. Este módulo debe estar en el mismo directorio que el archivo que contiene este código.

resultado = None

Inicializamos la variable resultado con el valor None.

try:
    a = int(input('Digite el primero numero: '))
    b = int(input('Digite el segundo numero: '))

Usando un bloque try, pedimos al usuario que ingrese dos números enteros (a y b).

 if a == b:
        raise NumerosIgualesException('Son iguales')

Si a y b son iguales, lanzamos una excepción personalizada llamada NumerosIgualesException.

resultado = a / b  # modificamos

Si a y b no son iguales, realizamos la operación aritmética (división) y asignamos el resultado a la variable resultado.

except TypeError as e:
    print(f'TypeError - Ocurrio un error: {type(e)}')

Si se produce un error de tipo, es decir, si el usuario ingresa un valor que no es un número entero, capturamos la excepción y la imprimimos en la consola.

except ZeroDivisionError as e:
    print(f'ZeroDivision - Ocurrio un error: {type(e)}')

Si se produce un error de división por cero, capturamos la excepción y la imprimimos en la consola.

except Exception as e:
    print(f'Exception - Ocurrio un error: {type(e)}')

Capturamos cualquier otra excepción que no haya sido manejada anteriormente e imprimimos su tipo en la consola.

else:
    print('No se arrojo ninguna excepcion')  # es opcional se ejecuta cuando no hay excepciones

Si no se ha lanzado ninguna excepción, imprimimos un mensaje indicando que no se ha producido ninguna excepción.

finally:
    print('Ejecucion de este bloque finally')  # siempre se va a ejecutar

El bloque finally se ejecuta siempre, independientemente de si se ha lanzado una excepción o no. En este caso, imprimimos un mensaje para indicar que se está ejecutando este bloque.

print(f'El resultado es: {resultado}')
print('seguimos...')

Finalmente, imprimimos el resultado de la operación aritmética (si se ha realizado) y un mensaje para indicar que el programa sigue ejecutándose.

**Clase NumerosIgualesException**

Este código define una clase llamada NumerosIgualesException que extiende la clase base Exception en Python.

Aquí está la documentación del código:

class NumerosIgualesException(Exception):  # Extiende de la clase

Definimos una nueva clase llamada NumerosIgualesException que extiende la clase base Exception. Al extender la clase Exception, la nueva clase puede ser lanzada como una excepción en el programa.

def __init__(self, mensaje):
    self.mensaje = mensaje

Definimos un constructor para la clase NumerosIgualesException que toma un parámetro llamado mensaje. El constructor asigna el valor de mensaje a un atributo de instancia de la clase llamado self.mensaje. Este atributo se utiliza más tarde para almacenar información sobre la excepción que se lanzó.

En resumen, esta clase se utiliza para definir una excepción personalizada llamada NumerosIgualesException. Cuando se lanza esta excepción, se proporciona un mensaje que se almacena en un atributo de instancia de la excepción. Luego, este mensaje se puede utilizar para informar al usuario sobre lo que salió mal en el programa.

URL GIT: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/PYTHON/Leccion01