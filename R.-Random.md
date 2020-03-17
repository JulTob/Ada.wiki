```Ada
with Ada.Numerics.Discrete_Random;
...

subtype Faces is Positive range 1 .. 20;

package RandInt is new
  Ada.Numerics.Discrete_Random(Result_Subtype => Faces);
-- package RandInt is new
  Ada.Numerics.Discrete_Random(Faces);
   -- Creates a custom object-package
-- use RandInt; --?
...

Dice: RandInt.Generator;
Face: Faces:= 1;
...
Randint.Reset(Dice);
Randint.Reset( Gen => Dice);
Face:= Randint.Random(Gen => Dice);
Face:= Randint.Random(Dice);
```