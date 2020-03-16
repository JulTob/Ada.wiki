```Ada
with Ada.Numerics.Discrete_Random;
...

subtype Faces is Positive range 1 .. 20;

package Randice is new
   Ada.Numerics.Discrete_Random(Result_Subtype => Faces);
   -- Creates a custom object-package
...

Dice: Randice.Generator;
Face: Faces:= 1;
...
Randice.Reset( Gen => Dice);
Face:= Randice.Random(Gen => Dice);
```