---
<p align=center>
This module handles the initialization of the main shell structure ('t_msh').  
<br>
It sets up environment variables, hostname, user information, and command lists.
</p>

---

## **Key Functions**

<details>
<summary><strong>get_hostname(void)</strong>: Retrieves the hostname of the current machine by reading '/etc/hostname'. If it fails, defaults to "1337".</summary><br>

- **File Handling**:
  - Opens '/etc/hostname' with 'O_RDONLY'.
  - Uses 'get_next_line()' to read the hostname.
- **Fallback**:
  - If hostname is empty or unreadable, it sets it to "1337".
- **Returns**:
  - The hostname as a dynamically allocated string.
</details>

<details>
<summary><strong>shlvl(t_msh *sh)</strong> — Manages the shell level ('SHLVL') in the environment variables.</summary><br>

- **Retrieves**:
  - Fetches the current 'SHLVL' value from the environment.
- **Increments**:
  - Converts the value to an integer, increments it by 1.
  - Updates the value back in the environment.
- **Sets Default**:
  - If 'SHLVL' is not found, initializes it with "1".
- **Memory Management**:
  - Frees old value and allocated string after update.
</details>

<details>
<summary><strong>cmd_new(void)</strong> — Allocates and initializes a new command structure ('t_cmd').</summary><br>

- **Initializes**:
  - 'argc' to 0.
  - 'argv' to NULL.
  - 'redirects' to NULL.
  - 'redirect_failed' to false.
  - 'redirect_failed_path' to NULL.
  - 'input_fd' to STDIN_FILENO.
  - 'output_fd' to STDOUT_FILENO.
  - 'is_builtin' to false.
  - 'is_valid' to true.
  - 'next' to NULL.
- **Returns**:
  - A pointer to the newly allocated 't_cmd' structure.
</details>

<details>
<summary><strong>init_token(void)</strong> — Allocates and initializes a new token structure ('t_token').</summary><br>

- **Initializes**:
  - 'value' to NULL.
  - 'type' to 'TOKEN_WORD'.
  - 'expanded_empty' to false.
  - 'next' to NULL.
- **Returns**:
  - A pointer to the newly allocated 't_token' structure.
</details>

<details>
<summary><strong>init_sh(t_msh *sh, char **env)</strong> — Initializes the main shell structure ('t_msh').</summary><br>

- **Environment Setup**:
  - Calls 'init_env()' to initialize environment variables.
  - Calls 'shlvl()' to set the shell level.
  - Sets 'home', 'user', and 'hostname' from environment.
- **Initial Values**:
  - Initializes command list pointers, counters, and path.
  - Resets 'exit_status' and error flags.
- **OLDPWD Handling**:
  - If 'PWD' exists, sets 'OLDPWD' in the environment.
- **Returns**:
  - 'SUCCESS' on successful initialization, 'FAILURE' on error.
</details>

---

## **Interactions with Other Modules**
- **Main** → Called by 'main()' to initialize the shell.
- **Env** → Uses 'init_env()', 'set_var()', and 'extract_var()' to handle environment variables.
- **Parser** → Provides initial shell configuration used during parsing.
- **Execution** → Supplies initial command structures.
- **Cleanup** → Structures created here are freed in cleanup procedures.

---

## **Notes**
- This module handles all memory allocations for:
  - Shell context ('t_msh')
  - Command structures ('t_cmd')
  - Token structures ('t_token')
- It ensures the shell environment is properly loaded and shell-level is incremented.
- If any memory allocation fails, it gracefully handles errors and exits with `FAILURE`.
