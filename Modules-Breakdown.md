# Components

<details>
<summary><strong>main.c</strong> — Entry point and main loop</summary><br>

**Key Functions:**<br>
- `main()` — Initializes shell context, sets up signals, and starts the shell loop  
- `loop()` — Interactive main loop: reads, parses, and executes input  
- `read_multiline_input()` — Handles multiline inputs with pipe continuation (`|`)  
- `handle_input_line()` — Adds to history, parses, and delegates execution  

**Notes:**<br>
- Sets up signal handlers (`SIGINT`, `SIGQUIT`)  
- Gracefully handles `ctrl-C`, `ctrl-D`, and syntax edge cases  
- Memory-safe loop: resources are freed per iteration  
- Only uses `g_exit` as a global variable  
</details>

<details>
<summary><strong>init/init.c</strong> — Shell context and environment initialization</summary><br>

**Key Functions:**<br>
- `init()` — Sets up the shell’s main structure, env, vars  
- `get_hostname()` — Reads hostname from `/etc/hostname`  
- `shlvl()` — Increments or initializes SHLVL  

**Notes:**<br>
- Initializes fields: `env`, `home`, `user`, `hostname`, `OLDPWD`, `cmds`, `pipe_cnt`, `hd_cnt`  
- Depends on: `init_env()`, `extract_var()`, `set_var()`  
- Provides a clean setup step before main loop  
</details>

<details>
<summary><strong>parser/</strong> — Input parsing and variable expansion</summary><br>

<details>
<summary><strong>parser.c</strong> — Line parsing and token construction</summary><br>

**Key Functions:**<br>
- `parse_input()` — Cleans comments, splits line, expands tokens, builds token list  
- `get_token_type()` — Maps `|`, `>>`, `<<`, etc. to enum types  
- `fill_tokens()` — Allocates and links `t_token` list  
- `strip_unquoted_comment()` — Trims trailing comments (outside quotes)  

**Notes:**<br>
- Integrates with expansion before token creation  
- All allocation failures handled safely  
</details>

<details>
<summary><strong>parser_utils.c</strong> — Quote-aware parsing utilities</summary><br>

**Key Functions:**<br>
- `handle_dollar()` — Expands and appends `$VAR` or `$?`  
- `handle_single_quote()` — Preserves literal strings  
- `handle_double_quote()` — Allows `$VAR` expansion  

**Notes:**<br>
- Used by the tokenizer during quote expansion  
- Respects shell quoting rules  
</details>

<details>
<summary><strong>parser_expansion.c</strong> — `$VAR` and `$?` resolution</summary><br>

**Key Functions:**<br>
- `expand_token_value()` — Wrapper for expansion logic  
- `expand_core()` — Walks char-by-char through input  
- `expand_one()` — Resolves a single `$name`  
- `get_var_value()` — Fetches env value or shell status  

**Notes:**<br>
- Skips expansion in single quotes  
- Empty/undefined vars return `""`  
</details>
</details>

<details>
<summary><strong>tokenizer/</strong> — Input tokenization and list construction</summary><br>

<details>
<summary><strong>tokenizer.c</strong> — Splitting input into words/tokens</summary><br>

**Key Functions:**<br>
- `split_input()` — Tokenizes quoted/unquoted input  
- `get_next_token()` — Decides between word or special  
- `extract_word()` — Handles quote-nested words  

**Notes:**<br>
- Respects escapes and quoting  
- Calls `unescape_token()` post-processing  
</details>

<details>
<summary><strong>tokenizer_lst.c</strong> — Token linked list management</summary><br>

**Key Functions:**<br>
- `token_new()` — Allocates token with optional expansion  
- `token_add_back()` — Appends to list  

**Notes:**<br>
- Expands only if type is `TOKEN_WORD`  
</details>

<details>
<summary><strong>tokenizer_utils.c</strong> — Special characters and redirection token handling</summary><br>

**Key Functions:**<br>
- `unescape_token()` — Strips `\` from tokens  
- `is_special_char()` — Checks for `|`, `<`, `>`  
- `extract_special_char()` — Handles `>>`, `<<`, etc.  
- `process_token()` — Converts tokens into `t_cmd` nodes  

**Notes:**<br>
- Integrates heredoc detection (`<<`)  
- Used in `cmd_from_tokens()` during parsing  
</details>
</details>

<details>
<summary><strong>builtins/</strong> — Builtin command implementations and orchestration</summary><br>

<details>
<summary><strong>builtin_utils.c</strong> — Dispatcher and token-to-command conversion</summary><br>

**Key Functions:**<br>
- `run_builtin()` — Routes to specific builtin handler  
- `cmd_from_tokens()` — Constructs `t_cmd` list  
- `is_builtin_cmd()` — Returns true if command is builtin  

**Notes:**<br>
- Called in `exec_pipeline()` and `exec_child()`  
</details>

<details>
<summary><strong>cmd_cd.c</strong> — `cd` builtin</summary><br>

**Key Functions:**<br>
- `cmd_cd()` — Changes dir using `chdir()`, updates `PWD`, `OLDPWD`  
- `update_pwd_vars()` — Sets `OLDPWD` and `PWD`  

**Notes:**<br>
- Handles `cd`, `cd -`, and `cd ~`  
</details>

<details>
<summary><strong>cmd_echo.c</strong> — `echo` builtin</summary><br>

**Key Functions:**<br>
- `cmd_echo()` — Processes args, handles `-n` flags  
- `print_echo_args()` — Outputs all args spaced  
- `strip_outer_quotes()` — Removes outer quotes  
- `quote_type()` — Returns numeric quote type  

**Notes:**<br>
- Multiple `-n` flags allowed  
- Quotes stripped only if matching  
</details>

<details>
<summary><strong>cmd_env.c</strong> — `env` builtin</summary><br>

**Key Functions:**<br>
- `cmd_env()` — Lists environment variables with `=`  

**Notes:**<br>
- Fails if extra args  
</details>

<details>
<summary><strong>cmd_export.c</strong> — `export` logic</summary><br>

**Key Functions:**<br>
- `cmd_export()` — Handles no-arg (print) or assignment  
- `export_assign()` — Splits `key=value`  
- `is_valid_identifier()` — Validates export name  
- `print_exported_vars()` — Outputs sorted `declare -x`  

**Notes:**<br>
- Uses `copy_env_array()` and `sort_env()`  
</details>

<details>
<summary><strong>cmd_exit.c</strong> — `exit` builtin</summary><br>

**Key Functions:**<br>
- `cmd_exit()` — Handles argument checks, exits  
- `handle_not_numeric()` — Numeric string validation  

**Notes:**<br>
- Calls `free_minishell()` before exit  
</details>

<details>
<summary><strong>prompt_utils.c</strong> — Prompt formatting</summary><br>

**Key Functions:**<br>
- `build_prompt()` — Final string shown to user  
- `prompt_user()` — Formats `user@hostname:`  
- `append_pwd()` — Adds `~/folder` or `full/path`  
- `needs_pipe_continuation()` — Checks if line ends with pipe  

**Notes:**<br>
- Uses `$HOME` to simplify paths  
</details>
</details>

<details>
<summary><strong>env/</strong> — Environment variable management</summary><br>

<details>
<summary><strong>env_get.c</strong></summary><br>

**Key Functions:**<br>
- `init_env()` — Copies the system env  
- `extract_var()` — Gets `VAR=value` from `env`  

</details>

<details>
<summary><strong>env_set.c</strong></summary><br>

**Key Functions:**<br>
- `env_add_var()` — Grows env array  
- `set_var()` — Replaces or adds variable  
- `create_var_str()` — Joins `key=value`  
- `var_from_env()` — Returns index of var  

</details>

<details>
<summary><strong>env_utils.c</strong></summary><br>

**Key Functions:**<br>
- `copy_env_array()` — Deep copy of env  
- `sort_env()` — Used in `export` display  

</details>
</details>

<details>
<summary><strong>exec/</strong> — Command execution pipeline</summary><br>

<details>
<summary><strong>exec.c</strong> — Main pipeline logic</summary><br>

**Key Functions:**<br>
- `exec_tokens()` → `cmd_from_tokens()` → `exec_pipeline()`  
- `exec_pipeline()` — Forks each command  
- `run_single_command()` — Per-process fork/exec  
- `close_parent_pipe()` — Cleans FDs  

</details>

<details>
<summary><strong>exec_child.c</strong> — Child exec logic</summary><br>

**Key Functions:**<br>
- `exec_child()` — Handles redirections, builtins, binary exec  
- `try_exec_binary()` — Uses `get_cmd_path()` + `execve()`  
- `handle_cmd_error()` — Fallback for command not found  

</details>

<details>
<summary><strong>exec_cmd.c</strong> — Command struct utils</summary><br>

**Key Functions:**<br>
- `cmd_new()` — Zero-inits a `t_cmd`  
- `add_arg()` — Adds to `cmd->argv`  

</details>

<details>
<summary><strong>exec_utils.c</strong> — Path resolution</summary><br>

**Key Functions:**<br>
- `get_cmd_path()` — Extracts full path from `PATH`  
- `search_path_in_env()` — Walks through colon-split list  

</details>

<details>
<summary><strong>exec_signals.c</strong> — Execution-time signal masking</summary><br>

**Key Functions:**<br>
- `surpress_parent_sig()`  
- `restore_parent_sig()`  

</details>
</details>

<details>
<summary><strong>redirects/</strong> — Redirection and heredoc</summary><br>

<details>
<summary><strong>redirects.c</strong></summary><br>

**Key Functions:**<br>
- `process_redirect()` — Delegates redirect handling  
- `handle_redirect_in()` — Opens file for `<`  
- `handle_redirect_out()` — Opens file for `>` or `>>`  

</details>

<details>
<summary><strong>redirects_utils.c</strong></summary><br>

**Key Functions:**<br>
- `setup_redirections()` — Applies redirections  
- `handle_redirect_heredoc()` — Pipes heredoc input to cmd  

</details>

<details>
<summary><strong>heredocs.c</strong></summary><br>

**Key Functions:**<br>
- `process_heredoc()` — Forks a process for heredoc  
- `start_heredoc_child()` — Starts heredoc input reader  
- `heredoc_child()` — Reads until delimiter  
- `handle_heredoc_status()` — Waits and handles signals  

</details>
</details>

<details>
<summary><strong>free/</strong> — Memory cleanup utilities</summary><br>

<details>
<summary><strong>free_utils.c</strong> — Safe deallocation helpers</summary><br>

**Key Functions:**<br>
- `free_split()` — Frees `char **` arrays (e.g. `ft_split`, env)  
- `free_cmd()` — Recursively frees a `t_cmd` linked list and `argv` arrays  
- `free_token_list()` — Frees `t_token` list with values  
- `free_env_array()` — Frees env clone (`char **`)  
- `free_minishell()` — Frees `t_minishell` fields: `home`, `user`, `hostname`, and the struct  

**Notes:**<br>
- All functions check for `NULL` safety  
- Used during failure recovery and on exit  
- Centralized memory control to avoid leaks  

</details>
</details>

<details>
<summary><strong>error/</strong> — Error messaging and exit code propagation</summary><br>

<details>
<summary><strong>error.c</strong> — Unified error messaging</summary><br>

**Key Functions:**<br>
- `exit_error()` — Prints message to `stderr`, sets `g_exit`, returns `FAILURE`  
- `print_heredoc_warning()` — Bash-style warning if heredoc input ends unexpectedly  

**Notes:**<br>
- Used in allocation failures, invalid redirections, or syntax errors  
- Called from `init_env()`, `parse_input()`, and `heredoc_child()`  
- `g_exit` stores last error consistently as per 42 subject rules  

</details>
</details>