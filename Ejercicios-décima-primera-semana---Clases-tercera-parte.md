<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/70241433/232641212-badd6137-4ffe-4135-8e15-f29a619b83db.png"> 
</p>

Autor: Gutiérrez, Juan Carlos

Se define una clase llamada "Producto" con un atributo estático llamado "contadorProducto" inicializado en 0.
Un constructor de la clase "Producto" que toma dos parámetros: "nombre" y "precio". En el constructor, se incrementa el valor de "contadorProducto" en 1 y se asigna a "_idProducto" para asignar un identificador único a cada instancia de "Producto". Además, se asignan los valores de "nombre" y "precio" a los atributos "_nombre" y "_precio", respectivamente
Se define los siguientes métodos getter llamado "idProducto" que devuelve el valor de "_idProducto", un método getter llamado "nombre" que devuelve el valor de "_nombre", un método setter llamado "nombre" que toma un parámetro "nombre" y asigna su valor a "_nombre", un método getter llamado "precio" que devuelve el valor de "_precio", un método setter llamado "precio" que toma un parámetro "precio" y asigna su valor a "_precio" y por ultimo un método "toString()" que devuelve una cadena formateada que representa al objeto "Producto" y contiene su identificador, nombre y precio.

Este código define una clase "Producto" con propiedades como "idProducto", "nombre" y "precio". También incluye métodos para acceder y modificar estas propiedades, así como un método "toString()" para obtener una representación legible del objeto. El atributo estático "contadorProducto" se utiliza para asignar un identificador único a cada instancia de "Producto".

Autor: Valdez, Carlos Federico

Se define una clase llamada "Orden" con dos atributos estáticos: "contadorOrdenes" inicializado en 0 y "getMAX_PRODUCTOS()" que devuelve el valor fijo de 5.
Un constructor de la clase "Orden" que no toma ningún parámetro. En el constructor, se incrementa el valor de "contadorOrdenes" en 1 y se asigna a "_idOrden" para asignar un identificador único a cada instancia de "Orden". También se inicializan los atributos "_productos" como una matriz vacía y "_contadorProductosAgregados" como 0. luego se define un método getter llamado "idOrden" que devuelve el valor de "_idOrden" y por ultimo define un método llamado "agregarProducto(producto)" que toma un objeto "producto" como parámetro. Este método verifica si la longitud de la matriz "_productos" es menor que el valor máximo de productos permitidos (obtenido llamando al método estático "getMAX_PRODUCTOS()"). Si es así, agrega el producto a la matriz "_productos" utilizando el método "push()". Si se alcanza el límite máximo de productos, se muestra un mensaje en la consola indicando que no se pueden agregar más productos.
Se crea una instancia de la clase "Producto" llamada "producto1" con el nombre "Pantalón" y el precio 200, una segunda  instancia de la clase "Producto" llamada "producto2" con el nombre "Camisa" y el precio 150, se muestra en la consola el resultado del método "toString()" para el objeto "producto1" y el resultado del método "toString()" para el objeto "producto2".

Este código define una clase "Orden" que permite agregar productos a una orden. Cada orden tiene un identificador único y se limita la cantidad máxima de productos que se pueden agregar. También se crea y muestra información sobre dos objetos "Producto" llamados "producto1" y "producto2".

Autor: Balbuena, Fernando Nicolas

Se define el método "agregarProducto(producto)" que toma un objeto "producto" como parámetro. Este método verifica si la longitud de la matriz "_productos" es menor que el valor máximo de productos permitidos (obtenido llamando al método estático "getMAX_PRODUCTOS()"). Si es así, agrega el producto a la matriz "_productos" utilizando el método "push()". Si se alcanza el límite máximo de productos, se muestra un mensaje en la consola indicando que no se pueden agregar más productos. luego se define el método "mostrarOrden()" que muestra en la consola la información de la orden, incluyendo el identificador de la orden y la información de cada producto agregado, crean instancias de "Producto" llamadas "producto3", "producto4", "producto5", "producto6", "producto7" y "producto8" con diferentes nombres y precios.
Se crea una instancia de "Orden" llamada "orden1".
Se agrega "producto1" a "orden1" utilizando el método "agregarProducto()" y "producto2" a "orden1" utilizando el método "agregarProducto()".
Se muestra en la consola la información de "orden1" utilizando el método "mostrarOrden()", se crea otra instancia de "Orden" llamada "orden2" y
se agrega "producto3" a "orden2" utilizando 

