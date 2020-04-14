# Generics

Just like C++ templates, Generics allow doing Generic Packages that define algorithms for undefined types.
> #### `Generic_Swap.ads`
> ```Ada
> Generic Type Object is Private;  -- Object can be anything
> Package Generic_Swap Is
>    Procedure Swap (Left, Right: in out Object);
>    End Generic_Swap;
> ```
> #### `Generic_Swap.adb`
> ```Ada
> Package Body Generic_Swap Is
>    Procedure Swap (Left, Right : IN OUT Object) is
>      Temp: Object;
>      Begin
>        Temp:= Left; Left:= Right; Right:= Temp;
>        End Swap;
>   End Generic_Swap;
> ```
> #### `Test_Swap.adb`
> ```Ada
> with Generic_Swap;
> procedure Test_Swap is
>    type R is record N: Integer; end record;
>    procedure SwapR is new Swap(R);
>    A, B: R;
>    begin
>      SwapR(A,B);
>    End Test_Swap;
> ```

```Ada
generic
   type Element_Type is private;
   with function “<”(Left,Right : Element_Type) 
      return Boolean is <>;
package Sorters is
   type Element_Array is array (Natural range <>) of Element_Type;
   procedure Quick_Sort(Sequence: in out Element_Array);
   procedure Heap_Sort(Sequence: in out Element_Array);
   procedure Bubble_Sort(Sequence: in out Element_Array);
end Sorters;
```
```Ada
with Sorters;
Procedure Example is
   Package integer_Sorters is new Sorters(Element_Type =>Integer, “<” => Standard.”<”);
   Data:Integer_Sorters.Element_Array;
begin 
   ... 
   Integer_Sorters.Quick_Sort(Data);
end Example;
```
Here `Element_Type` and “`<`” must be provided.
`<>` indicates the compiler it should fill the required function if one is available.

# Universal Array Sort
```Ada
generic type Element is private;

type Index is (<>);
     with Function "<" (Left, Right : ELement) return Boolean;

type Array_Type is array (Index range <>) of Component;

procedure Sort( A: in out Array_Type);


```
