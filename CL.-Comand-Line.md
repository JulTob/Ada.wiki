# Command Line

The Comand Line Is one of the main services you need to know to produce Linux OS modules.

The pipe works by Arguments.

```Ada
with Ada.Command_Line;

package ACL renames Ada.Command_Line;

Command_Error: exception;

-- Check input 
 if ACL.Argument_Count /= 1 then
    raise Command_Error;
    end if;

-- Access Arguments
Var := String'Value( ACL.Argument(1) )


exception   
   when Command_Error =>
      Ada.Text_IO.Put_Line("Use: ");
      Ada.Text_IO.Put_Line("       " & ACL.Command_Name & " <file>");
```