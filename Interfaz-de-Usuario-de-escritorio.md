Nuestra aplicación de escritorio al inicializarse está vacía, requiere que se le cargue previamente un documento xml donde figuran los controles y los bloques en donde se agrupan.

![image](https://user-images.githubusercontent.com/92680605/204129840-04178574-ca55-4f8b-b8fe-35f823c197ef.png)

Si seleccionamos en el menú opciones -> Archivo se nos abre un explorador de archivos, en donde podemos seleccionar de la carpeta config un documento html

![image](https://user-images.githubusercontent.com/92680605/204129870-f4df0e7d-22c8-4943-8a28-cddc914bd51c.png)

![image](https://user-images.githubusercontent.com/92680605/204129876-4d5238d8-c77c-4f95-b0c5-06fc7269dbeb.png)

 
En la interfaz se cargan los bloques con los controles, en caso de ser necesario la interfaz dispone de barras de scroll para navegar entre los distintos bloques (Se pueden bloquear y desbloquejar desde el menu superior Opciones -> Bloquear Scroll).

Cada bloque esta compuesto por una area superior y 4 areas donde se ubicant los controles de ese bloque, agrupados por tipo. La area superior tiene el nombre del bloque y un boton que habilita o deshabilita las barras de scroll de las areas de los controles. 

Cada una de las 4 areas de los controles tiene controles de un tipo determinado, en la zona superior izquierda estan los switches que solo pueden tenr el estado activado o desactivado. En la zona superior derecha los sliders que nos permiten seleccionar un valor de un rango. En la zona inferior izquierda los Dropdowns, estos nos muestran un conjunto de opciones de las que tenemos que seleccionar una. En la zona inferior derecha los sensores, estos nos muestran información de un parametro, però no tienen ningún tipo de interacción.

Esta aplicación además tiene la funcionalidad de guardar capturas, llamadas snapshots. Estas capturas guardan los bloques con sus controles y además el estado en el que se encontraban todos los controles e indicadores, es decir los valores que tenían. Los snapshots una vez guardados se pueden cargar, de manera que podemos recuperar una configuración determinada de controles con sus valores.

![image](https://user-images.githubusercontent.com/92680605/204129883-7128fb03-a8fa-4e08-b5c2-aeb94b033111.png)

![image](https://user-images.githubusercontent.com/92680605/204129888-0cc3480d-9007-441c-b8da-7e3631ba47f4.png)


 
 


