```Ada
with Ada.Numerics.Discrete_Random;
...

subtype Faces is Positive range 1 .. 20;

package Random is new
  
Ada.Numerics.Discrete_Random(Result_Subtype => Vals);
...

Dice: Random.Generator;
Face: Faces:= 1;
...
Random.Reset( Gen => Dice);
Face:= Random.Random(Gen => Dice);
```