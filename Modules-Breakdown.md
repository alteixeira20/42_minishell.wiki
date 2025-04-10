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