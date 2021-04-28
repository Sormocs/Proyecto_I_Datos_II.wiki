Consiste en el diseño e implementación de un IDE para el pseudo lenguaje C!. El IDE debe presentar un layout que permita ver el áre del código, el conteo de líneas, botón para correr, consola y un log donde se registren los movimientos y errores y un área que permita ver las variables, su localización en memoria, la cantidad de referencias a esta misma y su valor. El pseudo lenguaje C! debe tener una sintaxis derivada del lenguaje C y también se asumen reglas iguales a las de este lenguaje. En la consola se debe imprimir todo lo que represente una llamada a esta misma con algún comando elegido por los estudiante, y en el log cualquier error interno, llamadas al servidor de memoria junto con lo que ocurre internamente. En el RAM live view se debe observar en tiempo real el estado de la RAM para saber de cada variable su nombre, valor, dirección de memoria y número de referencias.

El lenguaje C! posee los tipos de datos:
* int
* long
* char
* float
* double
* struct (datos primitivos, no soporta anidación)

Permite solamente un "scope" mediante { }, para deliitar la visibilidad de las variables que se encuentren dentro de los { }. Una de fuera se puede acceder, pero acceder desde afuera una de adentro no es posible.

Respecto a la memoria, se maneja desde un servidor aparte, que se conectaría con el IDE (el cuál funcionaría como cliente), por medio de los sockets y este realiza un único malloc de la memoria total y luego escucha peticiones y se comunica con el IDE por medio de un objeto JSON y en este se realizan todos los procesos relacionados al manejo de la memoria. Se lleva conteo de referencias y cuando una variable no es referenciada, se elimina en el garbage collector.