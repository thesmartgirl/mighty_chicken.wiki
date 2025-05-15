### **Handling Signals in a Shell with Multiple Child Processes**

If your shell **spawns child processes** (e.g., running commands like `ls`, `grep`, etc.), **signal handling must be adjusted** so that:

1. **The shell does not handle signals meant for the child process.**
2. **Child processes are properly terminated or ignored when a signal is received.**
3. **The shell does not exit unexpectedly when a child is killed.**

---

### **What Happens When Ctrl-C (`SIGINT`) is Pressed?**

#### **Scenario 1: Shell is waiting for user input (`readline()`)**

* The shell itself receives `SIGINT`.
* If properly handled (like in our previous implementation), it **refreshes the prompt without exiting**.

#### **Scenario 2: Shell is running a foreground child process (e.g., `sleep 10`)**

* The **child process** (not the shell) should receive `SIGINT`.
* If the child does not handle `SIGINT`, it **terminates**.
* The shell **must wait** for the child to terminate and then **print a new prompt**.

#### **Scenario 3: Shell has a background process (`&`)**

* Background processes **should not receive `SIGINT`** when the user presses `Ctrl-C` in the shell.
* They should only be terminated if explicitly killed (e.g., with `kill %1`).

---

### **Fixing Signal Handling in a Multi-Process Shell**

To **correctly manage signals** in a shell that spawns child processes, we must:

1. **Ignore `SIGINT` in the shell when running a child process.**
2. **Restore default `SIGINT` behavior in the child (so it terminates properly).**
3. **Wait for the child to exit, then print a new prompt.**

---

### **Implementation Example (Multi-Process Shell Handling `SIGINT`)**

```c
#include <stdio.h>
#include <stdlib.h>
#include <signal.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <readline/readline.h>
#include <readline/history.h>

volatile sig_atomic_t g_received_signal = 0;

void signal_handler(int sig)
{
    if (sig == SIGINT)
    {
        g_received_signal = SIGINT;
        rl_replace_line("", 0);
        rl_on_new_line();
        rl_redisplay();
    }
}

void run_command(char *input)
{
    pid_t pid = fork();

    if (pid == 0) // Child process
    {
        signal(SIGINT, SIG_DFL); // Restore default SIGINT behavior for the child
        execlp(input, input, NULL); // Execute command (simplified)
        perror("Command failed");
        exit(1);
    }
    else if (pid > 0) // Parent process
    {
        int status;
        signal(SIGINT, SIG_IGN); // Ignore SIGINT in the parent while waiting
        waitpid(pid, &status, 0); // Wait for the child to finish
        signal(SIGINT, signal_handler); // Re-enable SIGINT handling
    }
    else
    {
        perror("Fork failed");
    }
}

int main(void)
{
    char *input;

    // Set up signal handlers
    signal(SIGINT, signal_handler);
    signal(SIGQUIT, SIG_IGN);

    while (1)
    {
        input = readline("quack> ");
        if (!input) // Handle Ctrl-D (EOF)
        {
            printf("exit\n");
            break;
        }

        if (g_received_signal == SIGINT) // Handle Ctrl-C
        {
            g_received_signal = 0;
            free(input);
            continue;
        }

        if (*input) // Only execute non-empty input
        {
            add_history(input);
            run_command(input);
        }

        free(input);
    }

    return 0;
}
```

---

### **How This Works**

✅ **Shell ignores `SIGINT` while a child is running** (so it doesn’t interfere).
✅ **Child resets `SIGINT` to default** (so `Ctrl-C` kills only the child).
✅ **Shell restores signal handling after child exits** (to properly handle future signals).
✅ **`Ctrl-D` (`EOF`) exits the shell properly.**

---

### **Final Thoughts**

* **Foreground processes should receive `SIGINT` normally.**
* **Shell should ignore `SIGINT` while waiting for children.**
* **Background processes should not be interrupted by `Ctrl-C`.**
* **Using `waitpid()` ensures the shell doesn’t leave zombie processes.**

Would you like me to add support for background processes (`&`)? 🚀
