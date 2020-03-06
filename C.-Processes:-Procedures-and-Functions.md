# Processes
##  Procedures 
_`Processes`_. Reflects into **actions** when called.
##  Functions
Processes that produce **`data`**. It returns a **result** when called.

Procedures and Functions can be **overloaded**, and they will be chosen depending on the parameters’ types or libraries on the scope.

Notice that Ada does not require (or even allow) you to use an empty parameter list on functions that take no parameters. This means that function End_Of_File looks like a variable when it is used. This is considered a feature; it means that read-only variables can be replaced by parameterless functions without requiring any modification of the source code that uses that variable.



Processes can be declared in any declarative part.



```
procedure Say_Hi is
  Hi : string := "Hi!";
  begin
    put(Hi);
  end Say_Hi;

```
