The forth IDE is a simple Swing-GUI to write and debug forth programs.
Although the icons come from the eclipse project the IDE is pretty simple.
=stack content= 
The left side shows the current content of the data stack (upper area) and the return stack (lower area).
The buttons can be used to set the numeral system and to empty the stack.
The data stack area is usually empty. The content is only visible during debugging
since a forth program usually terminates when the stack is empty.
=the dictionary=
The upper right area shows the dictionary content in the order of definition,
the first word on the top the last one at the bottom.
The words may be ordered by any column.
The numeral system of the address column may be changed through the buttons.

The names of words that are redefined are striked out.
=editor=
The source editor is located un the lower middle area.
The content bay be loaded from and saved to a file.
To execute coe mark it and hit Ctrl-Enter or click of the "run engine" button of the debugger.
Use Ctrl-A to select the complete Text and Ctrl-L to select the current line.
=Output=
The upper middle area (right above the source editor) holds two tabbed areas.
The Output tab shows the output of the command execution.
The Error tab shows errors (mostly exceptions) that occured during execution.
The areas can be cleared with the buttons below the editor area.
=Debugger=
The lower right holds the debugging area.
The buttons correspond to the Eclise-IDE-buttons.
During stepwise execution the area shows the stack of the words that are currently executed.
Since the interpreter is also written in forth the interpreter interpretation is also
displayed in the execution stack. It takes some stacks to get through the interpreter till
you reach your own code. This is tedeious and might be changed in the future.
Currently there is no  support for break points.
=footer=
The status line shows the content of the user variables.
Since the only engine available is the Forth-83 engine.
Therefor the footer contains exactly the forth-83 engine user variables.    
