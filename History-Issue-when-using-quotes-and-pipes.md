Your line:

```c
grand.chicken.input = readline("\033[1;36mquack> \033[0m ");
```

is **technically valid** ANSI escape code for coloring the prompt cyan, **but it causes display glitches** (especially with `readline()` and arrow keys/history) **because `readline()` doesn’t know the prompt contains invisible characters**.

---

## 🔧 The problem

ANSI color sequences like `\033[1;36m` and `\033[0m` are **not visible characters**, but `readline()` **counts them as part of the prompt's length** unless told otherwise.

That leads to:

* **Broken arrow key behavior** (cursor moves to wrong places)
* **History scroll misalignments**
* **Backspace issues**

---

## ✅ The solution: Wrap invisible sequences in `\001` and `\002`

GNU Readline uses:

* `\001` (`SOH`) to mark the **start of a non-printing sequence**
* `\002` (`STX`) to mark the **end of a non-printing sequence**

So you should write:

```c
grand.chicken.input = readline("\001\033[1;36m\002quack> \001\033[0m\002 ");
```

Now `readline()` knows:

* The actual visible length is just `quack> `
* The coloring doesn’t affect cursor math

---

## ✅ TL;DR

### ❌ Bad (causes issues):

```c
readline("\033[1;36mquack> \033[0m ");
```

### ✅ Good (readline-safe):

```c
readline("\001\033[1;36m\002quack> \001\033[0m\002 ");
```

---

Let me know if you want to dynamically change colors or prompt content (e.g., include working directory or username).
