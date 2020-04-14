Upon instantiation, Ada generic data are duplicated;

```Ada
generic
   type T is private;
package Gen is
   type C is tagged record
      V : T;
    end record;
    G : Integer;
   end Gen;
```