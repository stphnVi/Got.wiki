## Huffman

El algorítmo de Huffman es un algorítmo de compresión de datos sin pérdida, por lo que evita ambigüedades . Este genera un árbol binario a partir de la frecuencia de los caracteres en un texto. Así, con la ubicacion de los caracteres en el arbol, se genera un código el cual es la representacion de la compresión del texto. Dicho proceso se invierte para obtener el texto original, de forma que se busca en el arbol segun el codigo para encontrar el caracter.
En el proyecto se usó este algorítmo para guardar los archivos del usuario en la base de datos, estos son comprimidos previo a la insercion en la base de datos y cuando se necesita acceder a ellos, se descomprimen, para luego hacer el manejo correspondiente.



