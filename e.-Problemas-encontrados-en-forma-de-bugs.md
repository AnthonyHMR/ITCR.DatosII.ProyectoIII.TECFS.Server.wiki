### Bug pasando archivos muy grandes
Cuando se trató de almacenar archivos con más de 1MB de tamaño el buffer del server empezó a crear múltiples archivos con la información cortada.
Se trató de mantener un buffer en el server de 4096 bytes y almacenar archivos que tengan ese o menor tamaño.
### Bug al utilizar huffman 
El algoritmo logra comprimir archivos grandes y los allmacena en otro archivo de menor tamaño, pero en ocasiones cuando el tamaño del archivo está en el orden de los kB comprime un archivo que tiene mayor tamaño. 
