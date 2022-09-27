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
# Open
Asocia el fichero físico con el nombre indicado por Name (que debe existir) con la variable de manejo de ficheros indicada por File, dejándolo abierto en el modo indicado por Mode.
```Ada
procedure Open (File : in out File_Type;
                Mode : in File_Mode;
                Name : in String;
                Form : in String := "");
```
El modo de apertura puede ser:
para los ficheros de texto, los secuenciales y las streams: In_File, Out_File o Append_File.
Para los ficheros de acceso directo: In_File, Inout_File o Out_File.
El parámetro Form generalmente no se usa; es un parámetro que depende del sistema y puede servir para cosas como proteger el fichero con una contraseña.
Open puede lanzar las excepciones: Status_Error, si el fichero ya está abierto. Name_Error, si el valor de Name no es válido para identificar un fichero, o no existe un fichero físico con ese nombre, Use_Error, si el entorno no permite la apertura del fichero con ese nombre (siéndo un nombre válido) y valor de Form.

```Ada
--  Se supone la existencia de una [cláusula de contexto](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/general/context_clause.html) ([with](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/reserved/with.html)/[use](http://www.gedlc.ulpgc.es/docencia/NGA/Ada2005/ada/reserved/use.html))
--  con la librería adecuada, de entre las listadas arriba
Fichero1, Fichero2 : File_Type;
...
Open (Fichero1, Out_File, Name => S1); 
Open (Fichero2, In_File, "c:\temp\otrofichero.dat");
```
# Close
Cierra el fichero asociado con la variable de manejo de ficheros indicada por File.
```Ada
procedure Close (File : in out File_Type);
```
Close lanza la excepción Status_Error si el fichero no está abierto.
```Ada
--  Se supone la existencia de una cláusula de contexto with/use
--  con la librería adecuada, de entre las listadas arriba
Fichero1 : File_Type;
...
Open (Fichero1, Out_File, Name => S1); 
...
Close (Fichero1);
```

# Reset
Reabre el fichero asociado con la variable de manejo de ficheros indicada por File en el modo indicado por Mode (el mismo en que estaba abierto si Mode se omite).
```Ada
procedure Reset (File : in out File_Type[; Mode : in File_Mode);
```
Reset lanza la excepción Status_Error, si el fichero no está abierto y la excepción Use_Error si el sistema no permite realizar la operación de reapertura en el modo especificado.
```Ada
--  Se supone la existencia de una cláusula de contexto with / use 
--  con la librería decuada, de entre las listadas arriba
Fichero1 : File_Type;
...
Open (Fichero1, Out_File, Name => S1); 
...
Reset (Fichero1);
```
# Delete
Elimina el fichero físico asociado con la variable de manejo de ficheros indicada por File.
```Ada
procedure Delete (File : in out File_Type);
```
Delete puede lanzar las excepciones: Status_Error, si el fichero no está abierto o  Use_Error, si el sistema no permite eliminar el fichero.
```Ada
--  Se supone la existencia de una cláusula de contexto with/use 
--  con la librería adecuada, de entre las listadas arriba
Fichero1, Fichero2 : File_Type;
...
Create (Fichero1, Name => S1); 
Create (Fichero2, Name => "c:\temp\unfichero.dat");
```

# Mode
Devuelve el modo en el que está abierto el fichero asociado con la variable de manejo de ficheros indicada por File.
```Ada
function Mode (File : in File_Type) return File_Mode;
```
Mode lanza la excepción Status_Error si el fichero no está abierto .
```Ada
-- Se supone la existencia de una clausula de contexto (with/use)
--  con la librería adecuada, de entre las listadas arriba
Fichero1 : File_Type;
...
Open (Fichero1, Out_File, Name => S1); 
...
if Mode (Fichero1) = Out_File then
   Reset (Fichero1, In_File);
end if;
```

# Name 

Devuelve el Nombre del fichero que está abierto y asociado con la variable de manejo de ficheros indicada por File.

```Ada
function Name (File : in File_Type) return String;
```
Name lanza la excepción Status_Error si el fichero no está abierto y la excepción Use_Error si es un fichero temporal sin nombre.
```Ada
-- Se supone la existencia de una clausula de contexto with/use
--  con la librería adecuada, de entre las listadas arriba
Fichero1 : File_Type;
...
Open (Fichero1, Out_File, Name => S1); 
...
Put_Line (Name (Fichero1) = Out_File);

```

# Is_Open
Devuelve True si el fichero representado por File está abierto y False en caso contrario.
```Ada
function Is_Open (File : in File_Type) return Boolean;
```
```Ada
-- Se supone la existencia de una clausula de contexto with/use
--  con la librería adecuada, de entre las listadas arriba
Fichero1 : File_Type;
...
Open (Fichero1, Out_File, Name => S1); 
...
if Is_Open (Fichero1) then
   Close (Fichero1);
end if;
```

# End_Of_File
Devuelve True si se ha alcanzado el final del fichero representado por File y False en caso contrario.
```Ada
function End_Of_File (File : in File_Type) return Boolean;
```
```Ada
-- with/use...
Fichero : File_Type;
S1      : String := "Mi_Fichero.dat";
...
Open (Fichero, In_File, Name => S1); 
...
while Not End_Of_File (Fichero) loop
   ...
end loop;

```