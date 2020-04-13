A subclass can inherit methods from a root class.

```Ada
type Root is tagged record
   F1: Integer;
   end record

procedure Meth(Self: Root);

procedure R_Meth(Self: Root'class) is begin Self.Meth; end r_meth;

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
```Ada
type Root_Access is access all Root’Class;
V : Root_Access := new A_Tree;
begin
Proc (V.all);
```
```Ada
procedure Method_2 (P : Root) is
begin
P.Method_1;
end;
```
```Ada
procedure Method_2 (P : Root) is
begin 
Root’Class (P).Method_1; --redispatching
end;

procedure Proc (P : Root’Class) is
begin
Root (P).Method_1; --primitive
end;
```