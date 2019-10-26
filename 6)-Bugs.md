## Estos son los bugs encontrados:

1. No se pueden leer archivos en formato docx o pdf, se soluciona por medio de instalación de las librerías necesarias

2. Problemas al especificar la ruta de los archivos, solucionado con una ruta general 

3. Al realizar la búsqueda en el árbol solo la realiza en un documento, se soluciona reiniciando el árbol cada vez que lee un documento

4. Al buscar el anterior o siguiente fragmento de texto en la ventana de resultados da un error cuando esta al principio o al final respectivamente, solucionado reiniciando el indice cuando se llega al limite

5. Al buscar una palabra se quedaban algunas palabras sin comparar debido a que se guardaban con un punto u otro carácter, se soluciono modificando el split, que este no solo se hiciera si encontraba un espacio sino también al encontrar un carácter.

6. Al abrir un texto este seguía hacia la derecha del textarea, se soluciono creando un limite hacia la derecha del textarea y si este se excedía siguiera en el siguiente reglón.

