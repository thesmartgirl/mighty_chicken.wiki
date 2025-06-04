- isatty for prompt, exit message and banner
- global variable for signal handling
- signal handling in main, parent, and child
- make sure not to execute empty commands
- make a local copy of the environment and pass it to child processes
- make sure execve finds any command

- integrate built-ins
- built-in norm
- signal no + 128
- signal handling for built in --> no need?

- free allocated memory
- close open fds