# Streams

```Ada
Ada.Text_IO, Ada.Sequential_IO, Ada.Direct_IO, Ada.Streams.Stream_IO
```
* [Creación de ficheros (Create)](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/functions/create.html)
* [Apertura de ficheros (Open)](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/functions/open.html)
* [Cierre de ficheros (Close)](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/functions/close.html)
* [Reapertura de ficheros (Reset)](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/functions/reset.html)
* [Eliminación de un fichero (Delete)](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/functions/delete.html)
* [Obtención del modo de apertura (Mode)](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/functions/mode.html)
* [Obtención del nombre de un fichero (Name)](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/functions/name.html)
* [Ver si un fichero está abierto (Is_Open)](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/functions/is_open.html)
* [Ver si se ha alcanzado el final de un fichero (End_Of_File)](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/functions/end_of_file.html)
* Entrada y Salida

# Create
Crea un fichero físico con el nombre indicado por Name y lo asocia con la variable de manejo de ficheros indicada por File, dejándolo abierto en el modo indicado por Mode.
```Ada
procedure Create(File : in out File_Type;
                 Mode : in File_Mode := default_mode;
                 Name : in String := "";
                 Form : in String := "");
```
El modo de apertura por omisión (Default_Mode) es Out_File (escritura) para los ficheros de texto, los secuenciales y las streams. Para los ficheros de acceso directo, es Inout_File (Lectura y escritura).
Si Name es una [ristra](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/general/ristras_de_caracteres.html) nula el fichero que se crea es temporal y se destruye al finalizar la ejecución.
El parámetro Form generalmente no se usa; es un parámetro que depende del sistema y puede servir para cosas como proteger el fichero con una contraseña.
Create puede lanzar las excepciones: Status_Error, si el fichero ya está abierto. Name_Error, si el valor de Name no es válido para identificar un fichero, o Use_Error, si el entorno no permite la creación de un fichero con ese nombre (siéndo un nombre válido) y valor de Form.

```Ada
--  Se supone la existencia de una [cláusula de contexto](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/general/context_clause.html) ([with](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/reserved/with.html)/[use](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/reserved/use.html))
--  con la librería adecuada, de entre las listadas arriba
Fichero1, Fichero2 : File_Type;
...
Create (Fichero1, Name => S1); 
Create (Fichero2, Name => "c:\temp\unfichero.dat");
```