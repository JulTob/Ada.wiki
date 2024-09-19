# Unchecked conversions

This Ada program demonstrates the use of unchecked conversions, a **potentially dangerous** feature in Ada that allows for direct conversion between incompatible types without type checking. This technique can be used to reinterpret the bit-level representation of one type as another.

```Ada
with Ada.Unchecked_Conversion; use Ada;
procedure Unchecked_Example is 
   
   -- Define a vector (array) of 4 integers
   type Vector is array (1 .. 4) of Integer; 
   
   -- Explicitly set the size of the vector in bits (4 * the size of an Integer)
   for Vector'Size use 4 * Integer'Size;             

   -- Define a record with 4 integer components
   type Data is                                     
      record
         V1 : Integer;
         V2 : Integer;
         V3 : Integer;
         V4 : Integer;
        end record;                                 

   -- Set the size of the record to match that of the array
   for Data'Size use 4 * Integer'Size;               

   -- Create an unchecked conversion function to convert from Vector to Data
   function Convert is new Unchecked_Conversion(Source => Vector, Target => Data);

   -- Initialize a vector and a record
   The_Vector : Vector := (2, 4, 6, 8);              
   The_Data   : Data   := (1, 3, 5, 7);              

   begin
      -- Perform unchecked conversion from the vector to the record
      The_Data := Convert(The_Vector);                  

      end Unchecked_Example;
```