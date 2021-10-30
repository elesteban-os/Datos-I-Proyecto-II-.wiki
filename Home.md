# Descripcion del problema:

# Descripcion de los algoritmos:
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