```Ada
  -- Text file input.
  -- Read and display a text file line by line.

with text_IO; use text_IO;

Procedure ReadFile IS
   File: File_type; -- File Handler
   Line: String(1..150);
   Last: Integer;
   Begin
      Open(File, IN_file, "MyText.txt" );
      While NOT End_of_file( File ) loop
         Get_line( File, Line, Last );
         Put_line( Line( 1 .. Last ) );
         End loop;
      Close(File);
   END ReadFile;


```