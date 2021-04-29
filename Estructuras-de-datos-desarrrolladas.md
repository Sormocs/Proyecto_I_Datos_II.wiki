Se utilizan listas enlazadas para distintos fines en este proyecto, como textos y memoria, además de que cada una posee funcionalidades aparte que le permiten integrarse mejor al programa y facilitar muchas funciones para interactuar con esta misma. 

## [Code TxT](https://github.com/Sormocs/Proyecto_I_Datos_II/blob/main/CodeTxT.h)
Una de estas es la de la clase Code TxT, esta lista se encara de guardar todos los textos en la interfaz, se crea una distinta para cada uno: cada columna del RAM Viewer, el log y la consola, y también el código y número de líneas. Los nodos de la lista corresponden a un objeto denominado línea, ya que en un inicio se planeaba utilizar solamente para el código, pero luego gracias a todas las funciones que se incorporaron después, se decidió usar esta misma lista para todo lo que requiriera texto, ya que permite mover el texto según los límites del espacio en el que se encuentre y también lleva conteo de cada línea, por lo que utilizar el mismo objeto como base para la lógica de todos los textos facilitaba bastante más el trabajo. También recalcar, que si hay ciertos métodos incluidos con funcionalidades exclusivas para el código, ya que si era necesario que el texto del código tuviera cierto comportamiento según el caso. Un claro ejemplo de esto es el método para enviar la información, que se basa en un atributo que mantiene su valor como el primer elemento de la lista, y conforme se da click en el botón de next, para avanzar en como se corre el código, este va avanzando al siguiente nodo, y de esta manera logra enviar al server cada línea del código por separado y que se ejecute también de esta forma. Los demás textos que emplean esta lista solamente utilizan su método Draw, que se encarga de colocar cada texto de cada línea en la pantalla, según la posición que cada línea tenga definida. Cada vez que se inserta una línea nueva, se aumentan los valores de las posiciones para el texto y se aumenta también el contador de líneas de la lista. No hay un método para borrar, ya que se reutiliza el espacio, el nodo queda y luego se modifica su valor, pero no se borran las líneas en ningún momento, a menos que se resetee el objeto, el cual devuelve la primera posición a un valor de nullptr. 


***
## [AvaiList](https://github.com/Sormocs/Proyecto_I_Datos_II/blob/main/Server/MemoryList.h)
La estructura anterior es una lista doblemente enlazada con cabeza y cola que es usada para almacenar los 10 megas de memoria que se utilizarán durante la ejecución del código escrito en el IDE AtomiC!.
La lista en cuestión permite lo siguiente:
1. Solicitar el primer nodo y desenlazarlo de la lista con el fin de liberar su memoria o utilizar la memoria en otro fin.
2. Obtener el el nodo ubicado en la posición del índice. Como añadido, soporta introducir índices negativos que hacen un conteo regresivo que comienza en la cola y se dirige hacia la cabeza. 
3. Pedir el primer o último elemento.


***
## [Memory List](https://github.com/Sormocs/Proyecto_I_Datos_II/blob/main/Server/MemoryList.h)
Esta estructura es una lista doblemente enlazada con cabeza y cola que hereda de la clase AvaiList. Es usada para almacenar la memoria que se encuentre utilizada durante la ejecución del código.
Esta estructura incluye, además de las que incluye AvaiList, las siguientes: 
1. Cambiar el valor de un nodo buscado por su nombre.
2. Obtener un nodo mediante referencia o mediante llamada normal.
3. Obtener el tamaño de la lista.