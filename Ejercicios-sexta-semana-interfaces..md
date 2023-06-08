<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>


# **Gutiérrez, Natalia**:
* ## `public interface IAccesoDatos`

El código presentado es una interfaz en Java llamada `IAccesoDatos` que contiene cuatro métodos abstractos sin cuerpo:`insertar()`,`listar()`,`actualizar()`y`eliminar()`.
Además, la interfaz define una constante `MAX_REGISTRO` con un valor de 10.
```java
package accesodatos;

public interface IAccesoDatos {
    int MAX_REGISTRO = 10;

    void insertar();

    void listar();

    void actualizar();

    void eliminar();

}
```
La interfaz `IAccesoDatos` es una plantilla que define los métodos que deben ser implementados por cualquier clase que la implemente. Los métodos `insertar()`,`listar()`,`actualizar()`y`eliminar()` son métodos de acceso a datos que se utilizar comúnmente en aplicación que interactúan con base de datos o archivos. Cada método debe ser implementado por la clase que implementa la interfaz, y su implementación dependerá de la fuente de datos que se esté utilizando.

La constante `MAX_REGISTRO` es una constante de clase que se puede utilizar en cualquier parte del código que tenga acceso a la interfaz `IAccesoDatos`. Esta constante se utiliza para definir el número máximo de registros que se pueden manejar en una sola operación de acceso a datos.


***
# **Gutiérrez, Alejo**:
* ## `public class ImplementacionMySql`
El código presentado es una clase en Java llamada `ImplementacionMySql` que implementa la interfaz `IAccesoDatos`.La clase `ImplementacionMySql` tiene cuatro métodos `insertar()`,`listar()`,`actualizar()`, y `eliminar()`, que anulan los métodos abstractos de la interfaz `IAccesoDatos`. Cada método simplemente imprime un mensaje en la consola.

```java
package accesodatos;

public class ImplementacionMySql implements IAccesoDatos{
    @Override
    public void insertar() {
        System.out.println("Insertar desde MySql");
    }

    @Override
    public void listar() {
        System.out.println("listar desde MySql");
    }

    @Override
    public void actualizar() {
        System.out.println("actualizar desde MySql");
    }

    @Override
    public void eliminar() {
        System.out.println("eliminar desde MySql");
    }
}
```

La clase `ImplementacionMySql` es una implementación concreta de la interfaz `IAccesoDatos`. Al implementar la interfaz, la clase debe proporcionar una implementación para cada método abstracto definido en la interfaz. En este caso, cada método simplemente imprime un mensaje en la consola que indica que se está realizando la operación correspondiente en MySQL.

Cada método en la clase `ImplementacionMySql` anula el método correspondiente en la interfaz `IAccesoDatos` utilizando la anotación `@Override`.Esto indica al compilador que el método en la clase es una implementación concreta del método abstracto definido en la interfaz.

En resumen, la clase `ImplementacionMySql` proporciona una implementación concreta de los métodos abstractos definidos en la interfaz `IAccesoDatos`. En este caso, la implementación simplemente imprime un mensaje en la consola, pero en una implementación real, estos métodos podrían interactuar con una base de datos MySQL para realizar operaciones de acceso a datos.

***
# **Gutiérrez, Juan Carlos:**
* ## `public class ImplementacionOracle`
El código presentado es una clase en Java llamada `ImplementacionOracle` que implementa la interfaz `IAccesoDatos`. La clase `ImplementacionOracle` tiene cuatro métodos `insertar()`,`listar()`,`actualizar()`y`eliminar()`, que anulan los métodos abstractos de la interfaz `IAccesoDatos`. Cada método simplemente imprime un mensaje en la consola.
```java
package accesodatos;

public class ImplementacionOracle implements IAccesoDatos {

    @Override
    public void insertar() {
        System.out.println("Insertar desde Oracle");
    }

    @Override
    public void listar() {
        System.out.println("listar desde Oracle");
    }

    @Override
    public void actualizar() {
        System.out.println("actualizar desde Oracle");
    }

    @Override
    public void eliminar() {
        System.out.println("eliminar desde Oracle");
    }

}
```
La clase `ImplementacionOracle` es una implementación concreta de la interfaz `IAccesoDatos`. Al implementar la interfaz, la clase debe proporcionar una implementación para cada método abstracto definido en la interfaz. En este caso, cada método simplemente imprime un mensaje en la consola que indica que se está realizando la operación correspondiente en Oracle.

Cada método en la clase `ImplementacionOracle` anula el método correspondiente en la interfaz `IAccesoDatos` utilizando la anotación `@Override`.Esto indica al compilador que el método en la clase es una implementación concreta del método abstracto definido en la interfaz.

En resumen, la clase `ImplementacionOracle` proporciona una implementación concreta de los método abstractos definidos en la interfaz `IAccesoDatos`. En este caso, la implementación simplemente imprime un mensaje en la consola, pero en una implementación real, estos métodos podrían interactuar con una base de datos Oracle para realizar operaciones de acceso a datos.

***
# **Espínola, Renzo:**
* ## `public class TestInterfaces`

El código proporcionado pertenece al paquete "test" y contiene una clase llamada`TestInterface` que tiene un método `main` que utiliza dos implementaciones diferentes de la interfaz `IAccesoDatos`. La interfaz `IAccesoDatos` es una interfaz que tiene un método llamado "listar". Las dos implementaciones de la interfaz son `ImplementacionMySql` e `ImplementacionOracle`, que se importan desde los paquetes "accesodatos".
El método "main" crea una instancia de `ImplementacionMySql` y llama al método "listar" de la interfaz `IAccesoDatos`. Luego, crea una instancia de `ImplementacionOracle` y llama al método imprimir() pasando la instancia de `ImplementacionOracle` como argumento. El método "imprimir()" toma un objeto de la interfaz `IAccesoDatos` como argumento y llama al método "listar()" de la interfaz.
```java
package test;

import accesodatos.IAccesoDatos;
import accesodatos.ImplementacionMySql;
import accesodatos.ImplementacionOracle;


public class TestInterfaces {
    public static void main(String[] args) {
    IAccesoDatos datos = new ImplementacionMySql();
    //datos.listar();
    //imprimir(datos);
    datos = new ImplementacionOracle();
    //datos.listar();
    imprimir(datos);
    }
    public static void imprimir(IAccesoDatos datos){
        datos.listar();
    }
}
```
En resumen, el código muestra cómo se pueden utilizar diferentes implementaciones de una interfaz para realizar diferentes tareas. En este caso, se utilizan dos implementaciones diferentes de la interfaz `IAccesoDato` para listar datos de diferentes bases de datos.

[Repositorio: https://github.com/CodeSystem2022/chacoDevsTeam](https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/84341332593cd70fe267e8b590bc74bb1051ad4e/JAVA/Leccion06/Interfaces/src/accesodatos)