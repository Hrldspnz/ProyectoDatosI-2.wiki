## Estructuras utilizadas

### Lista enlazada
Se utiliza una lista enlazada para almacenar los resultados de la búsqueda de texto, es decir almacena cada documento que contiene el texto buscado y los fragmentos de texto donde aparece el el texto buscado.
Esta fue creada a partir de una previamente existente y adaptada al proyecto.

### Árbol binario
Se utiliza un árbol binario en el cual se almacenan las palabras de los textos, en cada nodo almacenado este ademas guarda el archivo en el cual se encuentra, también el texto que tiene asociado alrededor y tiene asociado un nodo izquierdo y uno derecho.
Al ingresar cada palabra en el árbol se utiliza el método de compareTo() el cual hace una comparación léxica (orden alfabético) donde se compara la palabra ingresada con la raíz y si este es menor alfabéticamente hablando lo enviara hacia la izquierda y seguirá haciendo comparaciones hasta llegar a null donde almacenara el nodo, y el mismo es hacia la derecha si es mayor a la raíz.

### Búsqueda binaria
Para buscar una palabra en el árbol también se usó el compareTo ya que si en la comparación las palabras son iguales este devolverá un 0 esta comparación terminara hasta llegar a null.