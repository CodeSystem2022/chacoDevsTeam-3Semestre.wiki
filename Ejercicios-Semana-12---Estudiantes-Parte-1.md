<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>


# Proyecto Estudiantes parte 1 


# `Integrantes:`
### Juan Valladares
### Gutierrez Agustin
### Nicolas Balbuena 
### Borda Matias 

# `Codigo:`

        package UTN.conexion;

        import java.sql.Connection;
        import java.sql.DriverManager;
        import java.sql.SQLException;

        public class Conexion {
        public static Connection getConnection() {
        Connection conexion = null;
        //Variables para conectarnos a la base de datos
        var baseDatos = "estudiantes2022";
        var url = "jdbc:mysql://localhost:3306/" + baseDatos;
        var usuario = "root";
        var password = "admin";

        //cargamos la clase del driver de mysql en memoria
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            conexion = DriverManager.getConnection(url, usuario, password);
        } catch (ClassNotFoundException | SQLException e) {
            System.out.println("Ocurrio un error en la conexion: " + e.getMessage());
        }//Fin Catch
        return conexion;
    }//Fin metodo Connection}


# `Explicacion del Codigo:`

se trata de una clase llamada Conexion que proporciona un método estático llamado getConnection() para establecer una conexión a una base de datos MySQL utilizando JDBC (Java Database Connectivity).

Aquí está el significado de las diferentes partes del código:

La línea package UTN.conexion; especifica el paquete al que pertenece la clase Conexion. Los paquetes en Java se utilizan para organizar y agrupar clases relacionadas.

Luego, se importa la clase Connection del paquete java.sql y la clase DriverManager del paquete java.sql.DriverManager. Estas clases son necesarias para establecer la conexión y trabajar con bases de datos en Java.

La declaración de la clase Conexion comienza con public class Conexion.

Dentro de la clase, se declara el método estático getConnection(). Este método devuelve un objeto de tipo Connection, que representa la conexión a la base de datos.

Dentro del método getConnection(), se declaran varias variables para almacenar la información necesaria para establecer la conexión. Estas variables incluyen el nombre de la base de datos (baseDatos), la URL de conexión (url), el nombre de usuario (usuario) y la contraseña (password).

A continuación, se carga la clase del controlador de MySQL en memoria utilizando Class.forName("com.mysql.cj.jdbc.Driver"). Esto asegura que la clase del controlador esté disponible para su uso.

Luego, se establece la conexión llamando a DriverManager.getConnection(url, usuario, password), que devuelve un objeto de tipo Connection que representa la conexión a la base de datos. La URL de conexión se construye utilizando la URL base (jdbc:mysql://localhost:3306/) concatenada con el nombre de la base de datos.

Si ocurren excepciones durante el proceso de conexión, como la clase del controlador no encontrada (ClassNotFoundException) o un error en la conexión (SQLException), se capturan y se imprime un mensaje de error.

Finalmente, se retorna el objeto de tipo Connection que representa la conexión a la base de datos.

Este código encapsula la lógica necesaria para establecer una conexión a una base de datos MySQL utilizando JDBC, y el método getConnection() proporciona una forma conveniente para que otros componentes de la aplicación obtengan una conexión a la base de datos.

# `Codigo:`
    package UTN;

    import UTN.conexion.Conexion;
    public class Main {
    public static void main(String[] args) {
        var conexion = Conexion.getConnection();
        if(conexion != null)
            System.out.println("Conexion exitosa: "+conexion);
            else
            System.out.println("Error al conectarse");
    }//Fin main
    }//Fin clase


# `Explicacion del Codigo: `
representa una clase llamada "Main" dentro del paquete "UTN". Aquí hay una explicación línea por línea:

package UTN;: Esta línea establece el paquete en el que se encuentra la clase. El código pertenece al paquete "UTN".

import UTN.conexion.Conexion;: Esta línea importa la clase "Conexion" del paquete "UTN.conexion". Esto significa que la clase "Main" puede usar la clase "Conexion" sin tener que escribir el nombre completo cada vez.

public class Main {: Aquí se declara la clase "Main" como pública. Esto significa que la clase puede ser accedida desde otras clases.

public static void main(String[] args) {: Esta línea declara el método "main", que es el punto de entrada del programa. El método "main" es estático (static), lo que significa que se puede llamar sin crear una instancia de la clase "Main". Toma un arreglo de cadenas como argumento, que puede ser utilizado para pasar argumentos en la línea de comandos.

var conexion = Conexion.getConnection();: Esta línea declara una variable llamada "conexion" y la inicializa con el valor devuelto por el método estático "getConnection()" de la clase "Conexion". La palabra clave "var" se utiliza para inferir automáticamente el tipo de la variable en base al valor asignado.

if(conexion != null): Esta línea inicia una estructura condicional ("if") que verifica si la variable "conexion" no es nula. Si la conexión no es nula, se ejecuta el siguiente bloque de código. De lo contrario, se salta al "else" más adelante.

System.out.println("Conexion exitosa: " + conexion);: Si la conexión no es nula, esta línea imprime en la consola el mensaje "Conexion exitosa:" seguido del valor de la variable "conexion". La concatenación se realiza utilizando el operador "+".

else: Si la conexión es nula, se ejecuta el siguiente bloque de código.

System.out.println("Error al conectarse");: En caso de que la conexión sea nula, se imprime en la consola el mensaje "Error al conectarse".

}//Fin main: Este comentario indica el final del método "main".

}//Fin clase: Este comentario indica el final de la clase "Main".

En resumen, este código establece una conexión utilizando la clase "Conexion" y muestra un mensaje de éxito si la conexión es exitosa, o un mensaje de error si no lo es.


## URL `https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVA/Leccion12/SistemaEstudiantes/src/main/java/UTN`