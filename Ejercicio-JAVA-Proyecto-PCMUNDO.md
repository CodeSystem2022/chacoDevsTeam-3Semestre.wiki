<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232640719-3eabe899-465b-499a-ab27-4833f1eacec7.png"> 
</p>

CLASES:

**DispositivoEntrada.java**

Este código representa una clase Java llamada "DispositivoEntrada" que es parte del paquete "ar.com.system2023.mundopc". La clase tiene dos variables de instancia privadas, "tipoEntrada" y "marca", y un constructor que inicializa ambas variables.

Además, la clase proporciona métodos getter y setter para acceder a las variables privadas y cambiar su valor. También tiene un método toString() que devuelve una cadena que representa el objeto "DispositivoEntrada".

La variable "tipoEntrada" representa el tipo de entrada del dispositivo, mientras que "marca" representa la marca del dispositivo. El constructor de la clase "DispositivoEntrada" toma como argumentos el tipo de entrada y la marca del dispositivo y los inicializa en las variables correspondientes.

El método getter "getTipoEntrada()" devuelve el valor actual de la variable "tipoEntrada", mientras que el método setter "setTipoEntrada()" cambia el valor de la variable "tipoEntrada" por el valor especificado en el argumento.

El método getter "getMarca()" devuelve el valor actual de la variable "marca", mientras que el método setter "setMarca()" cambia el valor de la variable "marca" por el valor especificado en el argumento.

El método "toString()" devuelve una cadena que representa el objeto "DispositivoEntrada" que contiene la información sobre el tipo de entrada y la marca del dispositivo en un formato legible.

**Teclado.java**

Descripción
La clase Teclado es una subclase de DispositivoEntrada que representa un teclado como dispositivo de entrada en un sistema informático. La clase tiene un campo de idTeclado que almacena un identificador único para cada teclado creado. También tiene un campo estático contadorTeclados que lleva la cuenta del número de teclados creados. La clase Teclado tiene un constructor que toma dos argumentos: tipoEntrada y marca. El constructor utiliza el constructor de la superclase DispositivoEntrada para inicializar los campos de tipoEntrada y marca y luego incrementa el campo contadorTeclados y lo asigna al campo idTeclado del objeto actual.

Campos
idTeclado: campo privado de tipo entero final que almacena el identificador único del teclado.
contadorTeclados: campo privado de tipo entero estático que lleva la cuenta del número de teclados creados.
Constructores
Teclado(String tipoEntrada, String marca): constructor público que toma dos argumentos de tipo String: tipoEntrada y marca. El constructor utiliza el constructor de la superclase DispositivoEntrada para inicializar los campos de tipoEntrada y marca y luego incrementa el campo contadorTeclados y lo asigna al campo idTeclado del objeto actual.
Métodos
toString(): método público que devuelve una cadena que representa el objeto actual en formato de cadena. La cadena contiene el valor del campo idTeclado y los valores de los campos tipoEntrada y marca de la superclase DispositivoEntrada utilizando el método toString() de la superclase.
Herencia
La clase Teclado es una subclase de la clase DispositivoEntrada. La clase DispositivoEntrada es una superclase abstracta que define los campos y métodos básicos para un dispositivo de entrada. La clase Teclado hereda los campos y métodos de la superclase DispositivoEntrada y también agrega sus propios campos y métodos específicos de la clase Teclado.

**Raton.java**

Descripción
La clase Raton es una subclase de DispositivoEntrada que representa un ratón como dispositivo de entrada en un sistema informático. La clase tiene un campo idRaton que almacena un identificador único para cada ratón creado. También tiene un campo estático contadorRaton que lleva la cuenta del número de ratones creados. La clase Raton tiene un constructor que toma dos argumentos: tipoEntrada y marca. El constructor utiliza el constructor de la superclase DispositivoEntrada para inicializar los campos de tipoEntrada y marca y luego incrementa el campo contadorRaton y lo asigna al campo idRaton del objeto actual.

Campos
idRaton: campo privado de tipo entero final que almacena el identificador único del ratón.
contadorRaton: campo privado de tipo entero estático que lleva la cuenta del número de ratones creados.
Constructores
Raton(String tipoEntrada, String marca): constructor público que toma dos argumentos de tipo String: tipoEntrada y marca. El constructor utiliza el constructor de la superclase DispositivoEntrada para inicializar los campos de tipoEntrada y marca y luego incrementa el campo contadorRaton y lo asigna al campo idRaton del objeto actual.
Métodos
toString(): método público que devuelve una cadena que representa el objeto actual en formato de cadena. La cadena contiene el valor del campo idRaton y los valores de los campos tipoEntrada y marca de la superclase DispositivoEntrada utilizando el método toString() de la superclase.
Herencia
La clase Raton es una subclase de la clase DispositivoEntrada. La clase DispositivoEntrada es una superclase abstracta que define los campos y métodos básicos para un dispositivo de entrada. La clase Raton hereda los campos y métodos de la superclase DispositivoEntrada y también agrega sus propios campos y métodos específicos de la clase Raton.

**Monitor.java**

Descripción
La clase Monitor representa un monitor de visualización en un sistema informático. La clase tiene un campo idMonitor que almacena un identificador único para cada monitor creado. También tiene un campo estático contadorMonitor que lleva la cuenta del número de monitores creados. La clase Monitor tiene dos campos de instancia, marca y tamaño, que representan la marca y el tamaño del monitor, respectivamente. La clase Monitor tiene un constructor que toma dos argumentos: marca y tamaño. El constructor utiliza un constructor privado sin argumentos para inicializar el campo idMonitor y luego asigna los valores de marca y tamaño a los campos correspondientes. La clase Monitor también tiene métodos getter y setter para los campos marca y tamaño.

Campos
contadorMonitor: campo privado de tipo entero estático que lleva la cuenta del número de monitores creados.
idMonitor: campo privado de tipo entero final que almacena el identificador único del monitor.
marca: campo privado de tipo String que almacena la marca del monitor.
tamaño: campo privado de tipo String que almacena el tamaño del monitor.
Constructores
Monitor(): constructor privado sin argumentos que se utiliza para inicializar el campo idMonitor. Este constructor es llamado por el constructor público Monitor(String marca, String tamaño) utilizando la llamada a this().
Monitor(String marca, String tamaño): constructor público que toma dos argumentos de tipo String: marca y tamaño. El constructor utiliza el constructor privado Monitor() para inicializar el campo idMonitor y luego asigna los valores de marca y tamaño a los campos correspondientes.
Métodos
getMarca(): método público que devuelve la marca del monitor.
setMarca(String marca): método público que establece la marca del monitor a un valor dado.
getTamaño(): método público que devuelve el tamaño del monitor.
setTamaño(String tamaño): método público que establece el tamaño del monitor a un valor dado.
getIdMonitor(): método público que devuelve el valor del campo idMonitor.
toString(): método público que devuelve una cadena que representa el objeto actual en formato de cadena. La cadena contiene los valores de los campos contadorMonitor, idMonitor, marca y tamaño.
Herencia
La clase Monitor no hereda de ninguna otra clase

URL GIT: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/tree/main/JAVA/Leccion01/MundoPC/MundoPC/src/ar/com/system2023/mundopc