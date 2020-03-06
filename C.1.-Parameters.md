# Parameter Modes

Parameter Mode | Explanation
:--|--
*`in`*   | Read Only, treated as constant in the process. Default when omitted.
**`out`**| Assigns a value to it in the output environment. Uninitialized.
___`in out`___ | Reads to Initialize the parameter, but can be overwritten with new values in the environment.

# Default value
When omitted the value, it will take the default value.
```Ada
procedure Example 
 ( X: Integer; 
   Y: Integer := 0;
   Z: Integer := 1);     
```

# Calling
You can call a process in different ways:
```Ada
Example (1,2,3); --Ordered X,Y,Z
Example (1); --Will take default values
Example ( Z=> 2, X => 1 , Y => 0); --Named parameter association         
```

***
```Ada

--Non working example of a procedure syntaxis


procedure Mode_Example (X : in Integer:=0;    --Read only parameter with default value
                        Y : out Integer;      --Write only var 
                        Z : in out Integer) is
begin
X := 1; 
--  Error. Can’t modify an in parameter.

Y := X; 
--  Okay. Can read X and modify Y.

Z := Z + 1; 
--  Okay. Can read and write an in out parameter.

end Mode_Example;




--Named association:

Mode_Example(Z => Accumulator, X => N+15, Y => Output);
```