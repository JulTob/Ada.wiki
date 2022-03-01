You can use and overload operators in Ada.

You can use as a pre-operator:

`Example of quick type conversion`
```Ada
package Useful is
      function "+" (S: String) return Bounded_String;
end;
package body Useful is
   function "+" (S: String) return Bounded_String is
   begin
      return To_Bounded_String(S);
   end "+";
end Useful;

with Useful; use Useful;

```