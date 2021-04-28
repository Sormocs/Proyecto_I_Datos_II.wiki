## Interfaz y Sockets

En el programa se hace uso de SFML para la creación de la interfaz, la cual se debe ejecutar mediante un thread para que de esta manera funcione también la conexión con sockets con el servidor, ya que ambos requieren de un ciclo while que mantiene su ejecución hasta que se detenga el programa. Para hacer esto posible se emplea la biblioteca thread, para así ejecutar a la vez el servidor y la interfaz.

El IDE actua como el cliente, por lo que para que este permita que el programa se siga corriendo, debe poder establecer conexión con el servidor, si este no se está ejecutando, el cliente termina su ejecución con un exit code 1. Si logra establecer la conexión, se inicia un ciclo while que se mantiene a la espera de cualquier mensaje que reciba proveniente del servidor, ya sean instrucciones, objetos de tipo JSON o errores notificados por el servidor, y se comunica con la interfaz para que realice algún proceso según sea el caso.

La interfaz, como ya se indició, se mantiene abierta mediante un ciclo while. Este ciclo se encarga de ir colocando en pantalla todos los botones y objetos en cada frame que se actualiza, y para cambiar valores, se actualiza propiamente los valores de los objetos, ya sean textos, botones o propiamente el cuadro de texto en el cual se introduce el código. En el mismo ciclo while se reciben los eventos tales como clicks, movimiento del mouse y cualquier tecla que se presione en el teclado, y realizar algún proceso según el evento que detecte.


***
## Parseo de código e intérprete.
Para la manipulación del código ingresado por el usuario, el algoritmo implementado busca principalmente las palabras clave: `int`, `long`, `float`, `double`, `char` o `struct`. Una vez encontrado, el texto que procede, corresponderá al nombre de la variable. Al lado contrario de la igualdad (`=`) se encuentran los datos. 
* *Todos los datos obtenidos en code parser, son manipulados por el administrador de memoria expuesto más adelante.
* Si el dato es de tipo `int` o `long` y se ingresa cualquier cosa que no sea una referencia o una variable o un número entero específicamente, el código terminará y mostrará un error en el Log.
* De otro modo, si el dato es de tipo `float `o `double`, el dato que se almacena tendrá coma flotante. Se aceptan números enteros en la declaración, sin embargo, se almacenará como de punto flotante.
* Un dato de tipo `char` es un dato único en C!, pues no es una variable numérica, ni una referencia, es un caracter. El dato requiere comillas simples (`'`) alrededor del caracter (`'a'`, por ejemplo).
* Los struct son meramente referencias a bloques de código con instrucciones dentro.


***

## Manipulación y administración de memoria.
El administrador de memoria es una instancia única que incluye dos listas doblemente enlazadas para el almacenamiento de la memoria.
Para la reserva de memoria se realiza un `malloc` de 10 * 2^20 bits o 10 MB y dividir la memoria reservada en 131 072 punteros de 8 bits de tipo Nodo, donde se almacenarán los datos.

* _Available Memory_ almacena 131 072 nodos vacíos con memoria disponible para utilizar.
* _Memory List_ almacena la memoria que está en uso. En esta memoria se almacenan nodos con el nombre de las variables, el valor como un puntero de tipo void, el tipo de variable que se está manipulando y el nombre de la clase a la que pertenece.

> Al guardar un dato nuevo, se ingresa el nombre de la variable, la clase a la que pertenece y el valor se recibe como un puntero vacío.
> Para almacenar el dato, previamente se realiza un casting hacia `void*` de la siguiente manera: `void* temp = (void*) new int( intVal );` cuando `intVal` es una variable de tipo `int` que almacena temporalmente el valor ingresado por el usuario. 