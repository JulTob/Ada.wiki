This writes the abc... twice. Once small caps, then big caps.

```Ada
with Ada.Text_IO; use Ada.Text_IO;

procedure hello is -- implicitly called by the environment task
  task My_Task;
  task body My_Task is
    begin
    for I in character range 'A'..'Z' loop
      Put_Line (" " & I);
      end loop;
    end My_Task;
  begin
  for I in  character range 'a' .. 'z' loop
    Put_Line (" " & I);
    end loop;
  end hello;
```