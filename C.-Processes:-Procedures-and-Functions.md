# Processes
##  Procedures 
_`Processes`_. Reflects into **actions** when called.
##  Functions
Processes that produce **`data`**. It returns a **result** when called.

### Methods
Another name for processes is **`methods`**. Especially if related to a class, or structures, and called from an element.

`element.method`

Method only applies if it belongs to something, and is _a method of_.

This lexicon is only to diferentiate that it belongs to a context. It may be that `append` a _method of text_, `withdraw` a _method of banking_, or `pop` a _method of the database_.

Methods don't exist _in a vacuum_.
***

Processes can be declared in any declarative part.



```Ada
procedure Say_Hi is
  Hi : string := "Hi!";
  begin
    put(Hi);
  end Say_Hi;

```
```Ada

```


Procedures and Functions can be **overloaded**, and they will be chosen depending on the parameters’ types or libraries on the scope.

Notice that Ada does not require (or even allow) you to use an empty parameter list on functions that take no parameters. This means that function End_Of_File looks like a variable when it is used. This is considered a feature; it means that read-only variables can be replaced by parameterless functions without requiring any modification of the source code that uses that variable.


