```Ada
with Text_IO; Use Text_IO;

Procedure Creatures is
   Task Bird;  
   -- One task, called bird
   Task Body Bird is
      speed : duration := 1.0;
   Begin
      put_line("I am a bird and I twitter");
      Loop
            Delay speed;   -- slow it down so you can watch the bird move
            Put_line("Twitter twitter");  -- blank the previous position
      end loop;
   End Bird;
Begin
-- The task is activated in parallel with the main prog.

   Null;  
   -- The main program has nothing to do - it just waits
   -- for the task to finish.
End Creatures;

```