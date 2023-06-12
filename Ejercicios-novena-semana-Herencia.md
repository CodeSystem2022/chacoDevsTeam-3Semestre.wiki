<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

# **CLASES:**

## **Persona.js**

### Autor: Valdez, Federico.

### Propiedades:

contadorPersonas: Es una propiedad estática de la clase Persona que se utiliza para llevar la cuenta del número total de personas. Se inicializa con el valor 0.

### Constructor:

El constructor de la clase Persona se define utilizando la palabra clave constructor y recibe los siguientes parámetros: nombre, apellido y edad.
Se incrementa el valor de contadorPersonas en 1 y se asigna como valor de la propiedad _idPersona de la instancia actual (this._idPersona).
Las propiedades _nombre, _apellido y _edad se inicializan con los valores de los respectivos parámetros.

### Métodos:

get idPersona(): Es un método getter que devuelve el valor de la propiedad _idPersona.
get nombre(): Es un método getter que devuelve el valor de la propiedad _nombre.
set nombre(nombre): Es un método setter que asigna el valor del parámetro nombre a la propiedad _nombre.
set apellido(apellido): Es un método setter que asigna el valor del parámetro apellido a la propiedad _apellido.
get edad(): Es un método getter que devuelve el valor de la propiedad _edad.
set edad(edad): Es un método setter que asigna el valor del parámetro edad a la propiedad _edad.
toString(): Es un método que devuelve una representación en cadena de texto del objeto Persona. Utiliza la interpolación de cadenas (backticks) para incluir los valores de las propiedades _idPersona, _nombre, _apellido y _edad.
En resumen, la clase Persona representa a una persona y cuenta con propiedades para el identificador, nombre, apellido y edad. El constructor inicializa las propiedades de la persona, y los métodos getter y setter permiten acceder y modificar las propiedades. El método toString() devuelve una representación en cadena del objeto Persona. La propiedad estática contadorPersonas lleva el registro del número total de personas creadas.



## **Cliente.js**

### Autor: Gutierrez, Juana Natalia.

La clase Cliente representa a un cliente y hereda las propiedades y métodos de la clase Persona. A continuación, se describen las principales partes del código:

### Propiedades:

contadorClientes: Es una propiedad estática de la clase Cliente que se utiliza para llevar la cuenta del número total de clientes. Se inicializa con el valor 0.

### Constructor:

El constructor de la clase Cliente se define utilizando la palabra clave constructor y recibe los siguientes parámetros: nombre, apellido, edad y fecharegistro.
Dentro del constructor, se llama al constructor de la clase padre Persona utilizando super(nombre, apellido, edad) para asignar los valores de nombre, apellido y edad a las propiedades correspondientes de la clase padre.
Se incrementa el valor de contadorClientes en 1 y se asigna como valor de la propiedad _idCliente de la instancia actual (this._idCliente).
La propiedad _fechaRegistro se inicializa con el valor del parámetro fecharegistro.

### Métodos:

get idCliente(): Es un método getter que devuelve el valor de la propiedad _idCliente.
get fecharegistro(): Es un método getter que devuelve el valor de la propiedad _fechaRegistro.
set fecharegistro(fecharegistro): Es un método setter que asigna el valor del parámetro fecharegistro a la propiedad _fechaRegistro.
toString(): Es un método que devuelve una representación en cadena de texto del objeto Cliente. Utiliza la interpolación de cadenas (backticks) para incluir los valores de las propiedades _idCliente y _fechaRegistro, así como la representación en cadena del objeto padre Persona obtenida mediante super.toString().
En resumen, la clase Cliente extiende la clase Persona e introduce propiedades y métodos específicos para representar a un cliente. Cuenta con un contador estático para llevar un registro del número total de clientes y un constructor que inicializa las propiedades del cliente. Además, proporciona métodos getter y setter para acceder y modificar la fecha de registro del cliente, así como un método toString() para obtener una representación en cadena del objeto Cliente.

## **Empleado.js**

### Autor: Gutierrez, Alejo H.

### Propiedades:

contadorEmpleados: Es una propiedad estática de la clase Empleado que se utiliza para llevar la cuenta del número total de empleados. Se inicializa con el valor 0.

### Constructor:

El constructor de la clase Empleado se define utilizando la palabra clave constructor y recibe los siguientes parámetros: nombre, apellido, edad y sueldo.
Dentro del constructor, se llama al constructor de la clase padre Persona utilizando super(nombre, apellido, edad) para asignar los valores de nombre, apellido y edad a las propiedades correspondientes de la clase padre.
Se incrementa el valor de contadorEmpleados en 1 y se asigna como valor de la propiedad _idEmpleado de la instancia actual (this._idEmpleado).
La propiedad _sueldo se inicializa con el valor del parámetro sueldo.

### Métodos:

get idEmpleado(): Es un método getter que devuelve el valor de la propiedad _idEmpleado.
get sueldo(): Es un método getter que devuelve el valor de la propiedad _sueldo.
set sueldo(sueldo): Es un método setter que asigna el valor del parámetro sueldo a la propiedad _sueldo.
toString(): Es un método que devuelve una representación en cadena de texto del objeto Empleado. Utiliza la interpolación de cadenas (backticks) para incluir los valores de las propiedades _idEmpleado y _sueldo, así como la representación en cadena del objeto padre Persona obtenida mediante super.toString().
En resumen, la clase Empleado extiende la clase Persona e introduce propiedades y métodos específicos para representar a un empleado. Cuenta con un contador estático para llevar un registro del número total de empleados y un constructor que inicializa las propiedades del empleado. Además, proporciona métodos getter y setter para acceder y modificar el sueldo del empleado, así como un método toString() para obtener una representación en cadena del objeto Empleado.

# **CLASES:**

## **PruebaPersona.js**

### Autor: Gutierrez, Juan (Commit N° 53fae29b98535837d336c1352c29b888aac7e009- Pull Request #342) - Ivan, Matias (Commit N° 6b8aa373d93b126d1099a3ef72a4418f3fa08ab3 - Pull Request #343)

### Fix: se realizo una correccion por el scrum master sobre la ubicacion del archivo PruebaPersona.js

### Clase Persona:

### Propiedades:

contadorPersonas: Es una propiedad estática de la clase Persona que se utiliza para llevar la cuenta del número total de personas. Se inicializa con el valor 0.

### Constructor:

El constructor de la clase Persona recibe los siguientes parámetros: nombre, apellido y edad.
Se incrementa el valor de contadorPersonas en 1 y se asigna como valor de la propiedad _idPersona de la instancia actual (this._idPersona).
Las propiedades _nombre, _apellido y _edad se inicializan con los valores de los respectivos parámetros.

### Métodos:

get idPersona(): Es un método getter que devuelve el valor de la propiedad _idPersona.
get nombre(): Es un método getter que devuelve el valor de la propiedad _nombre.
set nombre(nombre): Es un método setter que asigna el valor del parámetro nombre a la propiedad _nombre.
get apellido(): Es un método getter que devuelve el valor de la propiedad _apellido.
set apellido(apellido): Es un método setter que asigna el valor del parámetro apellido a la propiedad _apellido.
get edad(): Es un método getter que devuelve el valor de la propiedad _edad.
set edad(edad): Es un método setter que asigna el valor del parámetro edad a la propiedad _edad.
toString(): Es un método que devuelve una representación en cadena de texto del objeto Persona. Retorna una cadena que incluye los valores de las propiedades _idPersona, _nombre, _apellido y _edad.

### Clase Empleado:

### Propiedades:

contadorEmpleados: Es una propiedad estática de la clase Empleado que se utiliza para llevar la cuenta del número total de empleados. Se inicializa con el valor 0.

### Constructor:

El constructor de la clase Empleado recibe los siguientes parámetros: nombre, apellido, edad y sueldo.
Se llama al constructor de la clase padre Persona utilizando super(nombre, apellido, edad) para asignar los valores de nombre, apellido y edad a las propiedades correspondientes de la clase padre.
Se incrementa el valor de contadorEmpleados en 1 y se asigna como valor de la propiedad _idEmpleado de la instancia actual (this._idEmpleado).
La propiedad _sueldo se inicializa con el valor del parámetro sueldo.

### Métodos:

get idEmpleado(): Es un método getter que devuelve el valor de la propiedad _idEmpleado.
get sueldo(): Es un método getter que devuelve el valor de la propiedad _sueldo.
set sueldo(sueldo): Es un método setter que asigna el valor del parámetro sueldo a la propiedad _sueldo.
toString(): Es un método que devuelve una representación en cadena de texto del objeto Empleado. Utiliza la interpolación de cadenas (backticks) para incluir los valores de las propiedades _idEmpleado, _sueldo y la representación en cadena del objeto padre Persona obtenida mediante super.toString().
Clase Cliente:

### Propiedades:

contadorClientes: Es una propiedad estática de la clase Cliente que se utiliza para llevar la cuenta del número total de clientes. Se inicializa con el valor 0.

### Constructor:

El constructor de la clase Cliente recibe los siguientes parámetros: nombre, apellido, edad y fechaRegistro.
Se llama al constructor de la clase padre Persona utilizando super(nombre, apellido, edad) para asignar los valores de nombre, apellido y edad a las propiedades correspondientes de la clase padre.
Se incrementa el valor de contadorClientes en 1 y se asigna como valor de la propiedad _idCliente de la instancia actual (this._idCliente).
La propiedad _fechaRegistro se inicializa con el valor del parámetro fechaRegistro.

### Métodos:

get idCliente(): Es un método getter que devuelve el valor de la propiedad _idCliente.
get fechaRegistro(): Es un método getter que devuelve el valor de la propiedad _fechaRegistro.
set fechaRegistro(fechaRegistro): Es un método setter que asigna el valor del parámetro fechaRegistro a la propiedad _fechaRegistro.
toString(): Es un método que devuelve una representación en cadena de texto del objeto Cliente. Utiliza la interpolación de cadenas (backticks) para incluir los valores de las propiedades _idCliente, _fechaRegistro y la representación en cadena del objeto padre Persona obtenida mediante super.toString().

### Pruebas:

Se crean instancias de las clases Persona, Empleado y Cliente utilizando los constructores respectivos, y se imprimen sus representaciones en cadena mediante el método toString().
Las propiedades y métodos de las instancias se acceden utilizando la notación de punto y los métodos getter y setter definidos en las clases correspondientes.

GIT URL: https://github.com/CodeSystem2022/chacoDevsTeam-3Semestre/blob/main/JAVASCRIPT/TSLeccion07/PruebaPersonas.js