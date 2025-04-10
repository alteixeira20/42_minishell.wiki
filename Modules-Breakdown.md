# Modules:
<details>
<summary><strong>init/init.c</strong> — Shell context and environment initialization</summary><br>

**Key Functions**:
- `init(t_minishell *sh, char **env)`  
  Initializes the main shell structure and environment.
- `get_hostname()`  
  Retrieves the system hostname (fallback: `"1337"`).
- `shlvl()`  
  Handles SHLVL bumping logic (shell nesting level).

**Notes**:
- Handles key vars: HOME, USER, PWD, OLDPWD
- Depends on `extract_var()`, `set_var()`, `init_env()`
- Keeps `main.c` clean by isolating shell setup
</details>