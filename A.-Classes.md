To implement a proper class you need to use a package just as a library.

Inside it, you define the objects, the constructors, the methods and functions.

A class is the abstract collection of all these to one specific idea or concept.

> A class in C++ or Java corresponds to a tagged type in Ada.

```ADA
type T is tagged record
   V, W : Integer;
  end record;

type T_Access is access all T;

function F (V: T) return Integer;
procedure P1 (Pnt: access T);
procedure P2 (Pnt: T_Access);
-- Note that P2 is not a primitive of T—it does not have any parameters of type T. 
-- Its parameter is of type T_Access, which is a different type.
```
Once declared, primitives can be called like any subprogram with every necessary parameter specified,  or called using prefix notation. For example:
```Ada
declare
   V : T;
  begin
   V.P1; -- Wait what?? -- Check later
  end;
```




```Ada
type C (discriminant : type) is new parent_class 
   and interface
with record
  --  Declarations
end record; 
```



# Constructors

Constructors are functions that return objects of the class record, instantiated to some values.

```
function new_Web_Page return Web_Page is
...
```

# Destructors.
Usually automated, processes that deallocate the memory taken by the record object.

# Class as Access to structures

Another definition of classes is just `accesses to structures`. THese can be defined as follows:
```Ada
declare
   type R is Record
      A, B: Integer
      end record;
   type C is access R;
   Obj1, Obj2: C;
   type A_int is access Integer;
   int: A_int := new Integer;
   begin
     Obj1 := new R;
     Obj1.A := 0;
     Obj2 := Obj1;  
       -- They Point to the same object! -- Java style
     Obj2.A:= 1;
       -- Obj1.A is also 1 now

     -- Content access
     Obj1.all := (1,0);
     Obj2.all := Obj1.all;
     Obj2.A := Obj1.all.A; 
     -- The .all append is optionall if clear it mean 
     int.all := 0;
     -- Specifically refers to cocntent
     -- int := 0 mightn semantically mean "Ground-pointer"
     end;
```
