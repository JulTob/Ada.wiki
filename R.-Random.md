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


```Ada
 subtype Values is Natural range 10..50;
 package Random_Values is new  Ada.Numerics.Discrete_Random(Result_Subtype => Random_Values);

 Dice: Random_Values.Generator;
begin
 Random_Values.Reset(Gen => Dice);
 
 return Natural(Random_Values.Random(Gen => Dice));

```

```Ada
 Seed: Ada.Numerics.Float_Random.Generator;
begin
 Ada.Numerics.Float_Random.Reset(Seed);
 
 return ( Ada.Numerics.Float_Random.Random(Seed) );
 -- in the range 0.0 .. 1.0
```