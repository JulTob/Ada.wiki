To implement a proper class you need to use a package just as a library.

Inside it, you define the objects, the constructors, the methods and functions.

A class is the abstract collection of all these to one specific idea or concept.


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

