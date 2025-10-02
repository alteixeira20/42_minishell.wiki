> # Welcome to the **MiniShell** project wiki!
This space documents our structure, architecture, development strategies, and compliance with the 42 subject (it's currently outdated after fixing data leaks, some functions may have a different name or disappear)

## 🌐 Index

- [Project Structure](Project-Structure)
- [Architecture Overview](Architecture-Overview)
- [Modules Breakdown](Modules-Breakdown)
- [Makefile Explained](Makefile-Explained)
- [Testing & Debugging](Testing-Debugging)

---

## 🧭 About the Project

> *"As beautiful as a shell."* - Subject [minishell.pdf](https://github.com/user-attachments/files/19690999/minishell.pdf)

This project is about creating your very own little Bash: a fully functional shell written in C, adhering strictly to 42's Norm and system-level programming practices. It provides an opportunity to explore and master:

- Process and pipe management
- File descriptor handling
- Terminal I/O and signal management
- Environment variable parsing
- Redirection and command execution

---

## ✅ Core Objectives

The shell must:

- Display a working prompt and maintain command history
- Parse and execute commands using:
  - `$PATH`, relative or absolute paths
  - Redirections: `<`, `>`, `<<`, `>>`
  - Pipes: `|`
  - Environment variable expansion (`$VAR`, `$?`)
- Support quotes:
  - `'` blocks all interpretation
  - `"` allows `$` expansion but no other meta characters
- Handle signals like:
  - `Ctrl-C`: print a new prompt
  - `Ctrl-D`: exit shell
  - `Ctrl-\`: do nothing
- Use **only one global variable** to store signal status
- Be fully memory-leak free (except `readline()`)

---

## 🔨 Builtin Commands

The following built-ins must be implemented:

- `echo` with `-n` option
- `cd` with relative/absolute path
- `pwd` with no options
- `export`, `unset`, `env` with no options
- `exit` with no options

---

## 💡 Bonus Objectives

Implement:

- `&&`, `||` operators with grouping via parentheses
- Wildcard expansion using `*` for current directory matches

---

> This wiki is maintained alongside the codebase until project completion.
