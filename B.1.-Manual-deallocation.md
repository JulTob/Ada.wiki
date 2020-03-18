```Ada
with Ada.Unchecked_Deallocation;
with Ada.Text_IO;
use Ada.Text_IO;

procedure TestAccess is

  type Int_Access is access all Integer;

  int1: Int_access;
  int2: Int_Access;
--  procedure Deallocate is new Ada.Unchecked_Deallocation( int, Int_Access);

  begin

    int1:= new Integer'(7);
    int2:= int1;
    int2.all:= 3;
    --  Deallocate(int);

    Put(Integer'Image(int1.all));
    Put(Integer'Image(int2.all));

    end TestAccess;

```


```Ada
with Ada.Unchecked_Deallocation;
with Ada.Text_IO;

procedure Access_Type_Example is
  type Int_Access is access all Integer;
  type Flt_Access is access all Float;
  type Str_Access is access all String;
  
  to_int: Int_Access;
  to_flt: Flt_Access;
  to_Str: Str_Access;

  type My_Class is record
     To_Int: Int_Access;
     To_Flt: Flt_Access;
     To_Str: Str_Access;
     end record;

  Type My_Class_Access is access My_Class;
  
  Object: My_Class_Access;
  BackUp: My_Class_Access;

  -- Functions for deallocation.
  procedure Deallocate is New Ada.Unchecked_Deallocation( Container, My_Class_Access);
  procedure Deallocate is new Ada.Unchecked_Deallocation( To_Str, Str_Access);
  procedure Deallocate is new Ada.Unchecked_Deallocation( To_Flt, Flt_Access);
  procedure Deallocate is new Ada.Unchecked_Deallocation( To_Int, Int_Access);

  Test_Int: aliased Integer:= 94;

  begin
    -- Allocate memory to the pointers.
    Object:= New My_Class_Access;
    Object.To_int:= Test_Int'Access;
    Object.To_flt:= New Float'(0.0);
    Object.To_Str:= New String'("Hello World");

    BackUp:= Object;

    -- Print Object
    Put_Line("Object Content");
    Put_Line(" Integer: " & Integer'Image(BackUp.To_Int.all));
    Put_Line(" Float: "  & FLoat'Image(BackUp.To_Flt.all));
    Put_Line(" String: "  & BackUp.To_Str.all);
 
    -- Reset Object properties.
    BackUp.To_Int.all := 42;
    BackUp.To_Flt.all := 3.1415
    BackUp.To_Str.all := "Hello Ada";

    -- Print Object
    Put_Line("Backup Object Content");
    Put_Line(" Integer: " & Integer'Image(BackUp.To_Int.all));
    Put_Line(" Float: "  & FLoat'Image(BackUp.To_Flt.all));
    Put_Line(" String: "  & BackUp.To_Str.all);

    -- Print Object
    Put_Line("Object Content");
    Put_Line(" Integer: " & Integer'Image(BackUp.To_Int.all));
    Put_Line(" Float: "  & FLoat'Image(BackUp.To_Flt.all));
    Put_Line(" String: "  & BackUp.To_Str.all);
```