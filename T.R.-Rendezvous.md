A rendezvous is a synchronization between two tasks, allowing them to exchange data and coordinate execution. 

Ada’s
rendezvous facility cannot be modeled with C++ or Java without complex machinery. 

Therefore, this section will just
show examples written in Ada.

```Ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is

   task After is
     entry Go;
     end After ;
   task body After is
     begin
     accept Go;
     Put_Line ("After");
     end After;
begin
Put_Line ("Before");
After.Go;
end;
```

The Go entry declared in After is the external interface to the task. 

In the task body, the accept statement causes the
task to wait for a call on the entry. 

This particular entry and accept pair doesn’t do much more than cause the task to wait until Main calls `After.Go`. 

So, even though the two tasks start simultaneously and execute independently, they can
coordinate via Go. 

Then, they both continue execution independently after the rendezvous.

The entry/accept pair can take/pass parameters, and the accept statement can contain a sequence of statements; while
these statements are executed, the caller is blocked.

# Parameter passing
```Ada
with Ada.Text_IO; use Ada.Text_IO;

procedure Main is

   task After is
       entry Go (Text : String);
     end After ;

   task body After is
     begin
       accept Go(Text : String) do;
          Put_Line ("After " & Text);
          end Go;
     end After;
begin
Put_Line ("Before");
After.Go("Call GO");
end;
```

In the above example, the Put_Line is placed in the accept statement. Here’s a possible execution trace, assuming a
uniprocessor:
1. At the begin of Main, task After is started and the main procedure is suspended.
2. After reaches the accept statement and is suspended, since there is no pending call on the Go entry.
3. The main procedure is awakened and executes the Put_Line invocation, displaying the string “Before”.
4. The main procedure calls the Go entry. Since After is suspended on its accept statement for this entry, the call
succeeds.
5. Tha main procedure is suspended, and the task After is awakened to execute the body of the accept statement.
The actual parameter “Main” is passed to the accept statement, and the Put_Line invocation is executed. As a
result, the string “After: Main” is displayed.
6. When the accept statement is completed, both the After task and the main procedure are ready to run. Suppose
that the Main procedure is given the processor. It reaches its end, but the local task After has not yet terminated.
The main procedure is suspended.
7. The After task continues, and terminates since it is at its end. The main procedure is resumed, and it too can
terminate since its dependent task has terminated.
The above description is a conceptual model; in practice the implementation can perform various optimizations to
avoid unnecessary context switches.

***

The accept statement by itself can only wait for a single event (call) at a time. The select statement allows a task to
listen for multiple events simultaneously, and then to deal with the first event to occur. This feature is illustrated by the
task below, which maintains an integer value that is modified by other tasks that call Increment, Decrement, and Get:

```Ada
task Counter is
   entry Get (Result : out Integer);
   entry Increment;
   entry Decrement;
   end Counter;

task body Counter is
  Value : Integer := 0;
  begin loop
    select
       accept Increment do
          Value := Value + 1;
          end Increment;
        or accept Decrement do
           Value := Value - 1;
           end Decrement;
        or accept Get (Result : out Integer) do
           Result := Value;
           end Get;
        or delay 1.0 * Minute;
           exit;
        end select;
   end loop;
   end Counter;
```
When the task’s statement flow reaches the select, it will wait for all four events—three entries and a delay—in parallel.
If the delay of one minute is exceeded, the task will execute the statements following the delay statement (and in this
case will exit the loop, in effect terminating the task). The accept bodies for the Increment, Decrement, or Get entries
will be otherwise executed as they’re called. These four sections of the select statement are mutually exclusive: at each
iteration of the loop, only one will be invoked. This is a critical point; if the task had been written as a package, with
procedures for the various operations, then a “race condition” could occur where multiple tasks simultaneously calling,
say, Increment, cause the value to only get incremented once. In the tasking version, if multiple tasks simultaneously
call Increment then only one at a time will be accepted, and the value will be incremented by each of the tasks when
it is accepted.
More specifically, each entry has an associated queue of pending callers. If a task calls one of the entries and Counter is
not ready to accept the call (i.e., if Counter is not suspended at the select statement) then the calling task is suspended,
and placed in the queue of the entry that it is calling. From the perspective of the Counter task, at any iteration of the
loop there are several possibilities:
There is no call pending on any of the entries. In this case Counter is suspended. It will be awakened by the first
of two events: a call on one of its entries (which will then be immediately accepted), or the expiration of the one
minute delay (whose effect was noted above).
• There is a call pending on exactly one of the entries. In this case control passes to the select branch with an
accept statement for that entry. The choice of which caller to accept, if more than one, depends on the queuing
policy, which can be specified via a pragma defined in the Real-Time Systems Annex of the Ada standard; the
default is First-In First-Out.
• There are calls pending on more than one entry. In this case one of the entries with pending callers is chosen,
and then one of the callers is chosen to be de-queued (the choices depend on the queueing policy).