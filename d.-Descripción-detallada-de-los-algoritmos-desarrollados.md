# Algoritmo de Huffman
El algoritmo consiste en la creación de un árbol binario que tiene cada uno de los
símbolos por hoja, y construido de tal forma que siguiéndolo desde la raíz a cada una de
sus hojas se obtiene el código Huffman asociado.<br/>
1. Se crean varios árboles, uno por cada uno de los símbolos del alfabeto,
consistiendo cada uno de los árboles en un nodo sin hijos, y etiquetado cada uno
con su símbolo asociado y su frecuencia de aparición.<br/>
2. Se toman los dos árboles de menor frecuencia, y se unen creando un nuevo
árbol. La etiqueta de la raíz será la suma de las frecuencias de las raíces de los
dos árboles que se unen, y cada uno de estos árboles será un hijo del nuevo
árbol. También se etiquetan las dos ramas del nuevo árbol: con un 0 la de la
izquierda, y con un 1 la de la derecha.<br/>
3. Se repite el paso 2 hasta que sólo quede un árbol.<br/>
Métodos: <br/>
`createArr()`: inicializa un vector de nodos y su frecuencia en 0. <br/>
`traverse(node, string)`:  recibe el nodo raíz del árbol y un valor binario para asignarlo de forma recursiva, al código que representa el caracter en el nodo.<br/>
`binToDec(string)`: convierte el string binario en su valor decimal.<br/>
`decToBin(int)`: toma un número entero y lo convierte en un string binario.<br/>
`createMinHeap()`: crea un heap de nodos de acuerdo con la frecuencia de aparición de los caracteres en el archivo.<br/>
`createCodes()`: Se generan los códigos de huffman para el archivo de entrada.<br/>
`saveEncodedFile()`: se guarda el archivo codificado.<br/>
`saveDecodedFile()`: se guarda el archivo decodificado para obtener el original.<br/>
`compress()`: comprime el archivo.<br/>
`decompress()`: descomprime el archivo.<br/>

