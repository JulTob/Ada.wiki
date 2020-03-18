# Access types <sub>Pointers</sub>

An `access` is just like an address. You can say _the house at the address '13 Paper Street'_ instead of having to show the actual house. Just like humans live in houses, data objects _live_ in memory spaces. 

> Note for C(++): Access types are _like_ pointers.   

Access objects are used to call other objects by reference. In the same ways the web page URL, or the house address, allows access to the web page or the house. It is like referring to a book’s chapter by its page number.

Ada access types must explicitly indicate the type of data to which they refer.

```Ada
x : aliased float;
px : access float := x'access;
```
```Ada
type Integer_Access is access Integer;
```
***
```Ada
Handle: access Buffer_type;
                    
...
Handle := new Buffer_Type; --Allocates a new buffer in the storage pool 
Handle.Start := 1; --We can refer to the buffer’s  components indirectly
Handle.all := My_Buffer; --All refers to the complete record
Handle.Start = Handle.all.Start;
-- Always True. Strictly speaking, an abbreviation
```

```Ada

Type Cell is
  record
    Next: access Cell;
    Value: Data;
end record

```

```Ada

Type Cell;   --Pre-Declaration;
Type Cell_Ptr is access Cell;
Type Cell is
  record
    Next: access Cell;
    Value: Data;
end record
...
List.Next := new Cell;

```

Access types often refer to record types as in these examples but can refer to any type. Access types may also be used to refer to subprograms and this is particularly important for certain repetitive operations and when communicating with programs in other languages.



```Ada

procedure ReadBuffer(Buffer: Buffer_Type) is  --Size?
   for b in Buffer’Range is
...
      Buffer’First;
      Buffer’Last;
...
```

```Ada
Type Buffer_Type is array (Integer  range <>) of Character;
...
B1: Buffer_Type ( 0 .. 15); 
B2: Buffer_Type ( 1 .. 16);
B3: Buffer_Type ( 16 .. 32);
...
B1 := B2; --Works because it's the same length
...
procedure Process_Buffer (Buffer : in Buffer_Type) is
begin
for I in Buffer’Range loop
 --Buffer(I);
end loop;
end Process_Buffer ;
...
I := B1’First; --is 0, First Index
I := B2’Last;  --is 16, Last Index

```
```Ada
Type String is array (Positive range <>) of Character;
--Indefinite length
```

These pointers can be used
to point to a variable that is a limited type or an object that is dynamically allocated on
the heap, assuming that the object is very large and making multiple copies of it either
cannot be done or is not recommended.

> The main difference to pointers is that you cannot do arithmetics to an Access. You cannot go beyond it's intended space, just as you can't go to a page on the next book by keep reading after you finish a book. 

> This prevents memory leaks altogether.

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