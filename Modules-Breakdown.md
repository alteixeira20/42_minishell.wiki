# Components

<details>
<summary><strong>main.c</strong> — Entry point and main loop</summary><br>

**Key Functions:**  
- `main()` — Allocates and initializes `t_msh`, sets signals, starts main shell loop  
- `loop()` — Handles prompt rendering, input reading, parsing, and execution  
- `read_multiline_input()` — Re-prompts if line ends with `|`, continues reading  
- `handle_input_line()` — Handles history, syntax checking, and calls `exec_ast()`  

**Notes:**  
- Sets up `SIGINT`, `SIGQUIT` using `sigaction`  
- Interactive-friendly: handles `ctrl-C`, `ctrl-D`  
- Parses and runs one command per loop iteration  
- Global state uses only `g_exit` (last exit code)  
</details>

<details>
<summary><strong>init/init.c</strong> — Shell context and environment initialization</summary><br>

**Key Functions:**  
- `init()` — Initializes `t_msh`, reads hostname, sets user info, and env  
- `get_hostname()` — Reads `/etc/hostname`, fallback to "1337"  
- `shlvl()` — Handles and increments `SHLVL`  

**Notes:**  
- Initializes: `env`, `user`, `hostname`, `home`, `pipe_cnt`, `hd_cnt`, etc.  
- Uses: `init_env()`, `extract_var()`, `set_var()`  
</details>

<details>
<summary><strong>parser/</strong> — Input parsing and variable expansion</summary><br>

<details>
<summary><strong>parser.c</strong></summary><br>

**Key Functions:**  
- `parse_input()` — Tokenizes and expands line into `t_token *`  
- `check_cmd_syntax()` — Detects syntax errors like lone pipes  
- `strip_unquoted_comment()` — Trims `#` outside quotes  

</details>

<details>
<summary><strong>parser_utils.c</strong></summary><br>

**Key Functions:**  
- `handle_dollar()` — Handles `$VAR` or `$?` expansion  
- `handle_single_quote()` — Preserves characters literally  
- `handle_double_quote()` — Allows variable expansion  

</details>

<details>
<summary><strong>parser_expansion.c</strong></summary><br>

**Key Functions:**  
- `expand_token_value()` — Expands full tokens  
- `expand_core()` — Core character-by-character parser  
- `expand_one()` — Parses a single `$VAR`  
- `get_var_value()` — Looks up value from env or `$?`  
</details>
</details>

<details>
<summary><strong>tokenizer/</strong> — Word and symbol tokenizer</summary><br>

<details>
<summary><strong>tokenizer.c</strong></summary><br>

**Key Functions:**  
- `split_input()` — Splits string into raw tokens  
- `get_next_token()` — Detects words vs symbols  
- `extract_word()` — Handles quoted word extraction  

</details>

<details>
<summary><strong>tokenizer_lst.c</strong></summary><br>

**Key Functions:**  
- `token_new()` — Creates and expands tokens  
- `token_add_back()` — Appends to token list  

</details>

<details>
<summary><strong>tokenizer_utils.c</strong></summary><br>

**Key Functions:**  
- `is_special_char()` — Detects `|`, `<`, `>`  
- `extract_special_char()` — Extracts `>>`, `<<`, etc.  
- `unescape_token()` — Removes shell-style escapes  
- `process_token()` — Converts token to `t_cmd` component  
</details>
</details>

<details>
<summary><strong>builtins/</strong> — Builtin command implementations</summary><br>

<details>
<summary><strong>builtins.c</strong></summary><br>

**Key Functions:**  
- `run_builtin()` — Dispatches builtin by `argv[0]`  
- `is_builtin_cmd()` — Detects if a command is builtin  

</details>

<details>
<summary><strong>builtins_utils.c</strong></summary><br>

**Key Functions:**  
- `build_cmd_list()` — Builds `t_cmd` list from tokens  
- `finalize_cmds()` — Sets `is_builtin` flags  

</details>

<details>
<summary><strong>Individual Builtins</strong></summary><br>

- `cmd_echo()` — Handles `-n`, quoted output  
- `cmd_cd()` — Supports `cd`, `cd ~`, `cd -`, updates `PWD`  
- `cmd_env()` — Lists `VAR=value` only  
- `cmd_exit()` — Supports arg validation and `exit N`  
- `cmd_export()` — Sorts and prints/export vars  
- `cmd_pwd()` — Uses `getcwd()`  
</details>

<details>
<summary><strong>prompt_utils.c</strong></summary><br>

- `build_prompt()` — `user@host:cwd$`  
- `needs_pipe_continuation()` — Detects `|` at end of line  
</details>
</details>

<details>
<summary><strong>exec/</strong> — Execution and pipeline management</summary><br>

<details>
<summary><strong>exec.c</strong></summary><br>

**Key Functions:**  
- `exec_ast()` — Parses + executes all commands  
- `exec_pipeline()` — Forks/executes each command in chain  
- `run_single_cmd()` — One fork-exec cycle  
- `wait_all_children()` — Waits and updates `g_exit`  

</details>

<details>
<summary><strong>exec_child.c</strong></summary><br>

**Key Functions:**  
- `exec_child()` — Called in child after fork  
- Detects builtin or binary, runs redirections  
</details>

<details>
<summary><strong>exec_cmd.c</strong></summary><br>

**Key Functions:**  
- `cmd_new()`, `add_arg()` — Build command structures  
- `cmd_from_tokens()` — Converts tokens to `t_cmd *` list  

</details>

<details>
<summary><strong>exec_utils.c</strong></summary><br>

**Key Functions:**  
- `get_cmd_path()` — Looks up binary in `PATH`  
- `search_path_in_env()` — Walks colon-delimited list  
</details>

<details>
<summary><strong>exec_signals.c</strong></summary><br>

- `surpress_par_sig()`, `restore_par_sig()` — Control parent signal state during fork  
</details>
</details>

<details>
<summary><strong>redirects/</strong> — Redirections and heredocs</summary><br>

<details>
<summary><strong>redirects.c</strong></summary><br>

**Key Functions:**  
- `process_redirect()` — Adds redirect to `t_cmd`  
- `handle_redirect_in()` — For `<`  
- `handle_redirect_out()` — For `>` or `>>`  

</details>

<details>
<summary><strong>redirects_utils.c</strong></summary><br>

**Key Functions:**  
- `setup_redirections()` — Opens and applies final redirections  
- `handle_redirect_heredoc()` — Sets up heredoc pipe for `<<`  

</details>

<details>
<summary><strong>redirects_apply.c</strong></summary><br>

**Key Functions:**  
- `open_all_outputs()`, `open_last_input()`  
- `apply_all_redirects()` — Final redirection resolution  

</details>

<details>
<summary><strong>redirects_exec.c</strong></summary><br>

- Duplicates FDs with `dup2()`  
- On error, exits child with `g_exit = 1`  

</details>

<details>
<summary><strong>heredocs.c</strong></summary><br>

- `write_heredoc_to_tmp()` — Creates file from heredoc input  
- `process_heredoc()` — Forks heredoc process  
- `handle_heredoc_status()` — Cleans up exit/signal state  

</details>

<details>
<summary><strong>heredocs_utils.c</strong></summary><br>

- `setup_heredoc_signals()`, `heredoc_tmpname()`  
- Manages heredoc paths and signal safety  
</details>
</details>

<details>
<summary><strong>env/</strong> — Environment utilities</summary><br>

<details>
<summary><strong>env_get.c</strong></summary><br>

- `init_env()` — Copies `envp`  
- `extract_var()` — Returns value from `VAR=val`  

</details>

<details>
<summary><strong>env_set.c</strong></summary><br>

- `env_add_var()` — Grows env  
- `set_var()` — Updates or adds key  
- `create_var_str()` — Joins `key=value`  

</details>

<details>
<summary><strong>env_utils.c</strong></summary><br>

- `copy_env_array()`, `sort_env()` — Used for `export`  
</details>
</details>

<details>
<summary><strong>signals/</strong> — Shell signal setup</summary><br>

- `set_interactive_signals()` — Main shell `SIGINT`/`SIGQUIT` setup  
- `setup_heredoc_signals()` — For heredoc child  
- `reset_child_signals()` — For `execve()` child  

</details>

<details>
<summary><strong>cleanup/</strong> — Safe memory cleanup</summary><br>

- `free_split()`, `free_token_list()`, `free_cmd()`  
- `free_minishell()` — Cleans all `t_msh` fields  
- Safe to call even in partial error states  

</details>

<details>
<summary><strong>error/</strong> — Error reporting and exit propagation</summary><br>

- `exit_error()` — Sets `g_exit`, prints to stderr  
- `print_heredoc_warning()` — Bash-like heredoc EOF message  

</details>