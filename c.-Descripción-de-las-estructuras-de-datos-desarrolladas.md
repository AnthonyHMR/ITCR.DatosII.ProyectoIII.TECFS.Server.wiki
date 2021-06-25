## Árbol Binario
Se implementa un árbol binario con el propósito de almacenar los nodos ordenados para codificar los caracteres presentes en un archivo .txt. Los nodos que se agregan en el árbol se entran según el orden que tengan en una cola de prioridad tomando en cuenta la frecuencia de cada caracter en el nodo. <br/> 
Métodos:<br/>
`createTree() `: establece la relación jerárquica de los nodos que se encuentran en la cola de prioridad, básicamente crea un nodo raíz y le asigna sus nodos hijos, `left` y `right` con el objetivo de codificar el archivo de entrada. <br/>
`traverse(nodo, string)`: este método recibe el nodo raíz del árbol y un valor binario para asignarlo de forma recursiva, al código que representa el caracter en el nodo. <br/>
`buildTree(code_char, path)`: método para reconstruir el árbol de Huffman cuando se está decodificando el archivo. Recibe el caracter que representa el código del nodo y el path donde se encuentra el archivo codificado. <br/>
`getTree()`: método que lee el archivo de entrada y los decodifica para agregar los valores respectivos al árbol. 