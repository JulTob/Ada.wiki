A subclass can inherit methods from a root class.

```Ada
type Root is tagged record
   F1: Integer;
   end record

procedure Meth(Self: Root);

procedure R_Meth(Self: Root'class);

papa : Root;
...
papa.Meth;
papa.R_Meth;
```
```Ada
type A_Tree is new Root with record
  F2: Integer;
  end Child;

  overriding 
  procedure Meth(Self: A_Tree);
  
  procedure A_Meth(Self: A_Tree);

  Child: A_Tree;
...
  Child.Meth;
  Child.A_Meth;
  Child.R_Meth;
```