# **Main Module** — Entry Point and Main Loop
This module serves as the starting point of the shell. It initializes the shell environment, enters the main event loop, and handles user input, parsing, and command execution.

---

## **Key Functions**

<details>
<summary><strong>main(int ac, char **av, char **env)</strong>: Initializes the shell structure ('t_msh'), sets environment variables, and starts the main event loop ('loop').</summary><br>

- **Initializes**:
  - 't_msh' structure using 'ft_calloc'.
  - Environment variables with 'init_sh'.
- **Calls**:  
  - 'loop' — Handles user interaction and command processing.
- **Cleans Up**:
  - Frees 'env', command list, and the main shell structure before exit.
- **Prints** `"exit\n"` when the shell ends.
</details>

<details>
<summary><strong>loop(t_msh *sh)</strong> — Main event loop of the shell.</summary><br>

- **Handles**:
  - Signal setup with 'set_interactive_signals'.
  - Prompts the user for input using 'read_multiline_input'.
  - Parses and executes each command line with 'handle_input_line'.
  - Breaks on EOF (Ctrl+D) or a failure in parsing.
- **Notes**:  
  - Runs infinitely until an EOF or an error occurs.
  - Uses readline to fetch user input with proper signal handling.
</details>

<details>
<summary><strong>read_multiline_input(t_msh *sh)</strong> — Reads a line of input from the user, with continuation support for multi-line commands.</summary><br>

- **Uses**:
  - 'build_prompt()' to display the shell prompt.
  - 'readline()' to capture user input.
  - 'read_continuation_loop()' for handling line continuations (`|` or unclosed quotes).
- **Returns**:
  - The complete command line, or `NULL` if EOF is detected.
</details>

<details>
<summary><strong>read_continuation_loop(char *line, t_msh *sh)</strong> — Handles the continuation of user input if a command is incomplete (e.g., ends with `|`).</summary><br>

- **Loops Until**:
  - Syntax is complete or 'readline()' returns `NULL`.
- **Uses**:
  - 'parse_input()' for token generation.
  - 'check_cmd_syntax()' to detect incomplete commands.
- **Memory Management**:
  - Frees previous lines and tokens, allocates new memory for concatenated input.
</details>

<details>
<summary><strong>handle_input_line(t_msh *sh, char *line)</strong> — Processes a single line of input.</summary><br>

- **History Handling**:
  - Adds valid commands to history with 'add_history()'.
- **Parsing and Execution**:
  - Parses tokens with 'parse_input()'.
  - Syntax is checked using 'check_cmd_syntax()'.
  - Executes the AST with 'exec_ast()' if syntax is valid.
- **Error Handling**:
  - Frees tokens and input line if errors are detected.
- **Global Variables**:
  - Updates 'g_exit' with the status of the execution.
</details>

---

## **Global Variables**
- **g_exit**:  
  - Type: 'int'  
  - Usage: Holds the last exit status of the shell for proper `$?` support.
  - Updated after every command execution.

---

## **Interactions with Other Modules**
- **Init** → 'init_sh()' is called to set up the environment.
- **Parser** → Uses 'parse_input()' for command tokenization.
- **Execution** → Uses 'exec_ast()' for command execution.
- **Signals** → Calls 'set_interactive_signals()' for proper signal behavior.
- **Cleanup** → Calls 'free_env_array()', 'free_cmd()', and 'free_minishell()' during cleanup.

---

## **Notes**
- This module represents the main lifecycle of the shell, from initialization to termination.
- It is entirely interactive, handling multi-line commands gracefully.
- Memory management is ensured through careful 'free()' calls.
