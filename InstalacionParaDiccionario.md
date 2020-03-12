# 
 Instalación del plugin (solo se realizara la primera vez):

    * Vamos a la dirección http://www.mediafire.com/?161lyjvy2x63xsa y descargamos el archivo.
   *  Ahora descomprimimos la carpeta que esta dentro del paquete que descargamos.
    * Abrimos MySQL  Workbench y seleccionamos en el menu superior la opción Scripting y luego Install Plugin/Module.
* Se abrirá una ventana y buscamos el archivo datadict_grt.py en la carpeta que descomprimimos en el paso 2.
* Aparecerá el resultado de la instalación.
* Reiniciamos MySQL Workbench.
Ahora si como generar el diccionario de datos.
*  Abrimos nuestro modelo ERR (al que queremos generar nuestro diccionario) en el apartado Data Modeling.
* Una vez abierto vamos al menú superior y seleccionamos la opción Plugins, luego Catalog , y por ultimo Generate HTML Data Dictionary.
* Aparecerá una ventana donde daremos nombre al archivo a generar y seleccionaremos la ruta donde queremos almacenar el archivo .html, damos click en el botón guardar y aparecerá el resultado de la acción.
* Ahora si buscamos el archivo en la ruta indicada y lo abrimos se abrira nuestro navegador web con el diccionario de datos.
