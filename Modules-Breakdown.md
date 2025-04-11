# Components

<details>
<summary><strong>init/init.c</strong> — Shell context and environment initialization</summary><br>

**Key Functions**:<br>
- `init(t_minishell *sh, char **env)` — Initializes the main shell structure and environment.<br>
- `get_hostname()` — Retrieves the system hostname (fallback: `"1337"`).<br>
- `shlvl()` — Handles SHLVL bumping logic (shell nesting level).<br><br>

**Notes**:<br>
- Handles key vars: HOME, USER, PWD, OLDPWD<br>
- Depends on `extract_var()`, `set_var()`, `init_env()`<br>
- Keeps `main.c` clean by isolating shell setup<br>

</details>
<details>
<summary><strong>parser/</strong> — Input parsing and tokenization module</summary><br>

<details>
<summary><strong>../parser.c</strong> — Parses input line into token list</summary><br>

**Key Functions**:<br>
- `parse_input()` — Main interface, converts input string to `t_token*` list<br>
- `get_token_type()` — Maps strings like `|`, `>>` to `t_token_type` enum<br>
- `fill_tokens()` — Allocates and links token structs from split input<br><br>

**Notes**:<br>
- Works with results from `split_input()`<br>
- Returns NULL on parse failure or memory errors<br>
- Now integrates with `parser_expansion.c` to support `$VAR` and `$?`<br>

</details>

<details>
<summary><strong>../parser_utils.c</strong> — Token splitting and quote-safe lexing</summary><br>

**Key Functions**:<br>
- `split_input()` — Tokenizes input string, handling quotes and spacing<br>
- `extract_word()` — Parses quoted and unquoted tokens<br>
- `extract_special_char()` — Parses `|`, `<`, `>`, `<<`, `>>`<br><br>

**Notes**:<br>
- Quote parsing is handled correctly<br>
- Used internally by `parser_input.c`<br>
- Isolates token boundary logic from token construction<br>

</details>

<details>
<summary><strong>../parser_expansion.c</strong> — Variable expansion for tokens</summary><br>

**Key Functions**:<br>
- `expand_token_value()` — Expands `$VAR` and `$?` in token strings<br>
- `expand_one()` — Resolves a single `$name` or `$?` occurrence<br>
- `get_var_value()` — Retrieves environment value or exit code<br>
- `handle_dollar()` — Helper for injecting expanded values into results<br>
- `append_char()` — Appends one character safely to the result buffer<br><br>

**Notes**:<br>
- Skips expansion inside single quotes<br>
- Expands variables inside double quotes or unquoted<br>
- Hooked directly into the parser before token creation<br>
- Handles undefined vars as empty strings<br>

</details>

</details>


<details>
<summary><strong>tokenizer/</strong> — Token creation and list utilities</summary><br>
<details>
<summary><strong>../token_utils.c</strong> — Token structure and list operations</summary><br>

**Key Functions**:<br>
- `token_new()` — Allocates and initializes a new token struct with value and type<br>
- `token_add_back()` — Appends a token to the end of a linked list<br><br>

**Notes**:<br>
- Moved from `parser_tokens.c` to isolate token construction logic<br>
- Supports the parser by handling token memory and list building<br>

</details>
</details>

<details>
<summary><strong>env/</strong> — Environment array manipulation</summary><br>
<details>
<summary><strong>../env_get.c</strong> — Env initialization and lookup</summary><br>

**Key Functions**:<br>
- `init_env()` — Duplicates system env to shell memory<br>
- `extract_var()` — Finds a variable’s value (returns copy)<br><br>

**Notes**:<br>
- Supports core shell setup<br>
- Handles safe env parsing for internal use<br>

</details>

<details>
<summary><strong>../> env_set.c</strong> — Env modification and expansion</summary><br>

**Key Functions**:<br>
- `env_add_var()` — Duplicates env and appends a new var<br>
- `set_var()` — Adds or replaces a var in env<br>
- `var_from_env()` — Searches env for a variable<br><br>

**Notes**:<br>
- Fully dynamic and memory-safe<br>
- Internally uses `create_var_str()` helper<br>

</details>
</details>

<details>
<summary><strong>exec/</strong> — Command execution and pipeline logic</summary><br>

<details>
<summary><strong>../exec.c</strong> — Pipeline orchestration and builtin handling</summary><br>

**Key Functions**:<br>
- `exec_tokens(t_token *tokens, t_minishell *sh)` — Converts token list into commands and starts execution<br>
- `exec_pipeline(t_cmd *cmds, t_minishell *sh, int in_fd)` — Manages forking, piping, and executing each command in the pipeline<br>
- `exec_child(...)` — Handles redirections and command execution logic in a child process<br>
- `close_parent_pipe(...)` — Cleans up file descriptors in the parent after each fork<br><br>

**Notes**:<br>
- Builtin commands without pipes are run in the parent process (no fork)<br>
- Handles heredoc and redirection chaining<br>
- Integrates with `run_builtin()` for native commands<br>

</details>

<details>
<summary><strong>../exec_utils.c</strong> — Command struct and path resolution utilities</summary><br>

**Key Functions**:<br>
- `get_cmd_path()` — Finds executable path using `PATH` environment variable<br>
- `search_path_in_env()` — Helper: looks for `cmd` in each path directory<br>
- `cmd_new()` — Allocates and zero-inits a new `t_cmd` structure<br>
- `add_arg()` — Dynamically appends an argument to `cmd->argv`<br><br>

**Notes**:<br>
- Modular design supports arbitrary command sizes<br>
- Uses internal `ft_strjoin_free()` for path building<br>
- Clean error handling for failed path or exec lookup<br>

</details>
</details>

<details>
<summary><strong>builtins/</strong> — Builtin command implementations</summary><br>

<details>
<summary><strong>cmd_cd.c</strong> — Change directory builtin</summary><br>

**Key Functions**:<br>
- `cmd_cd()` — Implements `cd` with support for `HOME`, `OLDPWD`, and `-`<br><br>

**Notes**:<br>
- Relies on `set_var()` and `extract_var()` for `PWD` and `OLDPWD`<br>
- Handles special cases like `cd` with no args or with `-`<br>

</details>

<details>
<summary><strong>cmd_echo.c</strong> — Echo builtin implementation</summary><br>

**Key Functions**:<br>
- `cmd_echo()` — Outputs arguments to stdout, respects `-n` flags<br><br>

**Notes**:<br>
- Handles multiple `-n` flags (e.g., `-nnn` is valid)<br>
- Proper spacing and newline logic<br>

</details>

<details>
<summary><strong>cmd_env.c</strong> — Env listing builtin</summary><br>

**Key Functions**:<br>
- `cmd_env()` — Lists environment variables with `=` present<br><br>

**Notes**:<br>
- Prints each valid env var on a new line<br>
- Handles excess arguments (returns error)<br>

</details>

<details>
<summary><strong>cmd_export.c</strong> — Export builtin and env management</summary><br>

**Key Functions**:<br>
- `cmd_export()` — Handles variable setting and sorting for `export`<br>
- `export_assign()` — Sets variable by splitting `key=value`<br>
- `print_exported_vars()` — Outputs sorted `declare -x key="value"`<br><br>

**Notes**:<br>
- Rejects invalid identifiers<br>
- Uses `copy_env_array()` and `free_env_array()` safely<br>
- **Fixed memory leak**: previously missing `free_env_array()` when args present<br>

</details>

<details>
<summary><strong>prompt_utils.c</strong> — Shell prompt generator</summary><br>

**Key Functions**:<br>
- `build_prompt()` — Builds the final shell prompt string<br>
- `prompt_user()` — Formats `username@hostname:`<br>
- `append_pwd()` — Appends current directory (`~/...`)<br><br>

**Notes**:<br>
- Replaces `$HOME` with `~` for clean paths<br>

</details>
</details>
<details>
<summary><strong>redirects/</strong> — Redirection logic and I/O setup</summary><br>

<details>
<summary><strong>../redirects.c</strong> — Redirection parsing and file handling</summary><br>

**Key Functions**:<br>
- `process_redirect()` — Parses redirection token and delegates file opening<br>
- `handle_redirect_in()` — Validates and opens file for input redirection (`<`)<br>
- `handle_redirect_out()` — Opens file for output redirection (`>` or `>>`)<br><br>

**Notes**:<br>
- Uses `open()` with correct flags (`O_TRUNC`, `O_APPEND`, etc.)<br>
- Replaces previous `input_fd` / `output_fd` safely<br>
- Validates that the token following a redirection is of type `TOKEN_WORD`<br>

</details>

<details>
<summary><strong>../redirects_utils.c</strong> — Runtime redirection setup</summary><br>

**Key Functions**:<br>
- `setup_redirections()` — Applies I/O redirections for a command before `execve()`<br><br>

**Notes**:<br>
- Handles pipe output fallback when `cmd->output_fd` is `STDOUT_FILENO`<br>
- Also redirects input from `pipe_fd[0]` or file as needed<br>
- Closes unused pipe ends to avoid fd leaks<br>

</details>
</details>
<details>
<summary><strong>free/</strong> — Memory cleanup utilities</summary><br>

<details>
<summary><strong>../free_utils.c</strong> — Deallocation for shell structures</summary><br>

**Key Functions**:<br>
- `free_split()` — Frees `char **` arrays from `ft_split`, env copies, etc.<br>
- `free_cmd()` — Recursively frees linked list of `t_cmd` structs and their `argv` arrays<br>
- `free_token_list()` — Frees token linked list (`t_token`) and values<br>
- `free_env_array()` — Frees dynamically created env arrays (`char **env`)<br>
- `free_minishell()` — Frees the main shell context and its subfields<br><br>

**Notes**:<br>
- Used at shell exit and during failed command parsing<br>
- All helpers are safe against NULL input<br>
- Keeps exit routines modular and clean<br>

</details>
</details>
<details>
<summary><strong>error/</strong> — Error handling and exit codes</summary><br>

<details>
<summary><strong>../error.c</strong> — Standard error exit utility</summary><br>

**Key Functions**:<br>
- `exit_error(msg, status)` — Prints an error message to `stderr`, sets `g_exit`, and returns `FAILURE`<br><br>

**Notes**:<br>
- Used across the shell for controlled exits (parse errors, file open fails, etc.)<br>
- Avoids exit() calls by centralizing status setting<br>
- `g_exit` is the only global variable as required by subject<br>

</details>
</details>
