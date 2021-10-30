# Descripcion del problema
Para este proyecto se desea utilizar los conceptos aprendidos en clase, como son estructuras de datos, así como investigar y adquirir nuevos conceptos, para el desarrollo de una aplicación con una interfaz web que permita enviar expresiones matemáticas a un servidor, utilizando sockets, para que este calcule el resultado de la operación y lo devuelva al cliente que hizo la solicitud, además el servidor debe contar con un registro para que así, cualquier cliente pueda solicitar las expresiones que solicitó anteriormente.

# Descripcion de los algoritmos
## Clase ExpressionTree
- ExpressionTree(): Constructor que crea un arbol con root como null
- createTree(String postfix): Metodo que llena el arbol con una expresion dada en notacion postfija
- getExpression(): Metodo que obtiene la expresion del arbol para evaluarlo

## Clase BinaryNode
- BinaryNode(String character): Constructor que crea un nodo para el arbol con un caracter dado e hijos nulos
- BinaryNode(String character, BinaryNode left, BinaryNode right): Constructor que crea un nodo para el arbol con un caracter e hijos dados
- getCharacter(): Metodo para obtener el caracter de este nodo
- setLeft(BinaryNode left): Metodo para asignar un nuevo hijo izquierdo
- getLeft(): Metodo para obetener el hijo izquierdo
- setRight(BinaryNode right): Metodo para asignar un nuevo hijo derecho
- getRight(): Metodo para obetener el hijo derecho

## Clase StackList
- push(Object data): Metedo para agregar un elemento al inicio de la pila
- pop(): Metodo para obtener y eliminar el primer elemento de la pila
- peek(): Metodo para ver el primer elemento de la pila

## Clase LinkedList
- LinedList(): Constructor que crea una lista vacia
- getHead(): Metodo para obtener la cabeza de la lista
- add(Object data): Metodo para agregar un elemento al inicio de la lista
- delete(): Metodo para obtener y eliminar el primer elemento de la lista

## Clase Node
- Node(Object data): Constructor para crear un nodo con un elemento dado y siguiente nulo
- getData(): Metodo para obtener elemento del nodo
- setNext(Node next): Metodo para asignar el siguiente nodo
- getNext(): Metodo para obetener el siguiente nodo

## Clase Client
- Client(): Constructor que inicializa el cliente y hace instancias para la lectura y la escritura de sockets.
- joinServer(): Método que ayuda a que la instancia de cliente se una al servidor.
- startClient(): Método que inicia la instancia de cliente.
- getID(): Método que retorna la identificación del cliente.

## Clase Server
- runServer(): Método que inicializa un servidor.
- newClient(): Método que queda a la espera de nuevos clientes y los asigna en la lista de clientes conectados.
- assignID(Socket socket): Método que asigna una identificación a un determinado socket.

## Clase Reader
- Reader(): Constructor que inicializa el lector de mensajes.
- read(): Función que lee los mensajes.

## Clase Sender
- Sender(): Constructor que inicializa el envío de mensajes.
- send(): Método que envía un mensaje.
