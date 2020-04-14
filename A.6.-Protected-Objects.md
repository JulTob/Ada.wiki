Although the rendezvous may be used to implement mutually exclusive access to a shared data object, an alternative
(and generally preferable) style is through a protected object, an efficiently implementable mechanism that makes the
effect more explicit. A protected object has a public interface (its protected operations) for accessing and manipulating
the object’s components (its private part). Mutual exclusion is enforced through a conceptual lock on the object, and
encapsulation ensures that the only external access to the components are through the protected operations.
Two kinds of operations can be performed on such objects: read-write operations by procedures or entries, and read-
only operations by functions. The lock mechanism is implemented so that it’s possible to perform concurrent read
operations but not concurrent write or read/write operations.
Let’s reimplement our earlier tasking example with a protected object called Counter:

```Ada
protected Counter is
  function Get return Integer;
  procedure Increment;
  procedure Decrement;
private
  Value : Integer := 0;
end Counter;

protected body Counter is
  function Get return Integer is
    begin
    return Value;
    end Get;

  procedure Increment is
    begin
    Value := Value + 1;
    end Increment;

  procedure Decrement is
    begin
    Value := Value - 1;
    end Decrement;
end Counter;
```