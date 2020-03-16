```Ada
with Ada.Numerics.Discrete_Random;
...

subtype Faces is Positive range 1 .. 20;

package Randint is new
   Ada.Numerics.Discrete_Random(Result_Subtype => Integer);
   -- Creates a custom object-package
...

Dice: Randint.Generator;
Face: Faces:= 1;
...
Randint.Reset( Gen => Dice);
Face:= Randint.Random(Gen => Dice);
```