# Algoritmo de Huffman
El algoritmo consiste en la creación de un árbol binario que tiene cada uno de los
símbolos por hoja, y construido de tal forma que siguiéndolo desde la raíz a cada una de
sus hojas se obtiene el código Huffman asociado.
1. Se crean varios árboles, uno por cada uno de los símbolos del alfabeto,
consistiendo cada uno de los árboles en un nodo sin hijos, y etiquetado cada uno
con su símbolo asociado y su frecuencia de aparición.
2. Se toman los dos árboles de menor frecuencia, y se unen creando un nuevo
árbol. La etiqueta de la raíz será la suma de las frecuencias de las raíces de los
dos árboles que se unen, y cada uno de estos árboles será un hijo del nuevo
árbol. También se etiquetan las dos ramas del nuevo árbol: con un 0 la de la
izquierda, y con un 1 la de la derecha.
3. Se repite el paso 2 hasta que sólo quede un árbol.
Métodos: <br/>
`createArr()`: inicializa un vector de nodos y su frecuencia en 0. <br/>
`traverse(node, string)`:  recibe el nodo raíz del árbol y un valor binario para asignarlo de forma recursiva, al código que representa el caracter en el nodo.
`binToDec(string)`: convierte el string binario en su valor decimal.
`decToBin(int)`: toma un número entero y lo convierte en un string binario.
`createMinHeap()`: crea un heap de nodos de acuerdo con la frecuencia de aparición de los caracteres en el archivo.
`createCodes()`: Se generan los códigos de huffman para el archivo de entrada.
`saveEncodedFile()`: se guarda el archivo codificado.
`saveDecodedFile()`: se guarda el archivo decodificado para obtener el original.

