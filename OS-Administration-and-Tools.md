# Administration
## [Rename USB-tty](./OS-Administration-and-Tools/Rename-USB-tty/new)
# Tools
## apt
<code>apt</code> is used to install software and update the system. Before installing new software and updating the system the software list has to be updated with <code>apt update</code>.

`apt upgrade` updates all software, `apt install name` installs software name, `apt search text` searches packages including text (with wildcards), `apt remove name` removes installed software name.

## screen
Multiple terminals in one 

`screen` starts a new session, a terminal opens, `screen -ls` lists all running screen sessions, `screen -r id` attaches to running screen session with id

<kbd>Ctrl</kbd> + <kbd>a</kbd>, <kbd>c</kbd> creates a new terminal

<kbd>Ctrl</kbd> + <kbd>a</kbd>, <kbd>p</kbd> or <kbd>n</kbd> goto to previous or next terminal

<kbd>Ctrl</kbd> + <kbd>a</kbd>, <kbd>d</kbd> deattaches from screen

<kbd>Ctrl</kbd> + <kbd>d</kbd> terminates the actual terminal


<code>function</code>
or
<pre>
function (what){
  println( "hi" );
}
</pre>

or

<syntaxhighlight lang="cpp">
#include <iostream>
int m2 (int ax, char *p_ax) {
    std::cout << "Hello World!";
    return 0;
}
</syntaxhighlight>

or

 function f(x){
   return i;
 }