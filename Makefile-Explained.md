---
> This page documents the structure, logic, and utilities of the `MiniShell` Makefile.

<details>
<summary><strong>🔧 Core Variables</strong> — File names, paths, flags</summary><br>

**Executables & Binaries**:<br>
- `NAME` — Output binary (`minishell`)<br>
- `LIBFT_REPO` — Remote git repo to clone `libft` if not present<br>

**Project Paths**:<br>
- `SRC_DIR` — Root source code directory<br>
- `LIBFT_DIR` — Cloned libft folder<br>
- `OBJ_DIR` — Directory where `.o` files are stored<br>

**Compiler Flags**:<br>
- `CFLAGS` — `-Wall -Wextra -Werror` for strict compiling<br>
- `DFLAGS` — `-g` for debugging support (Valgrind)<br>

</details>

<details>
<summary><strong>🧱 Object Rules</strong> — How source becomes `.o` files</summary><br>

**Automatic Compilation**:<br>

```makefile
$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	@mkdir -p $(@D)
	@$(CC) $(CFLAGS) $(DFLAGS) -c $< -o $@
```

- Ensures matching folders are created for each object file
- Applies `CFLAGS` and `DFLAGS` per `.c` source

</details>

<details>
<summary><strong>🛠️ Build Targets</strong> — Main and helper recipes</summary><br>

**`all` / default**:<br>
- Runs `make` on `libft` if missing
- Builds `minishell` binary

**`$(NAME)`**:<br>
- Links all compiled objects + libft + readline
- Outputs final executable

**`$(LIBFT)`**:<br>
- Clones libft if not already present
- Compiles silently using `make -C`

</details>

<details>
<summary><strong>🧽 Clean Targets</strong> — Removing build artifacts</summary><br>

**`make clean`**:<br>
- Deletes object files and executable **only if they exist**

**`make fclean`**:<br>
- Runs `clean`
- Also removes `libft/` if it was cloned

**Smart Printouts**:<br>
Each clean target only prints messages if work was actually done.

</details>

<details>
<summary><strong>📏 Norminette</strong> — Code style checks</summary><br>

**`make norm`**:<br>
- Runs Norminette on every source file
- Uses color-coded output:
  - ✅ for compliant files
  - ❌ for files with errors

</details>

<details>
<summary><strong>🧠 Valgrind</strong> — Memory leak checking</summary><br>

**`make valgrind`**:<br>
- Checks if `minishell` exists, builds it if needed
- Creates `readline.supp` suppression file on the fly
- Runs with `--leak-check=full`, suppressing false positives from `readline` and `add_history`
- Cleans up suppression file automatically

</details>

<details>
<summary><strong>❓ Help Target</strong> — Command reference</summary><br>

**`make help`**:<br>
- Prints available Makefile targets
- Parses inline comments using `awk`

```make
##@ Help Section
help:        ## Display this help page
```

</details>

<details>
<summary><strong>🎨 Color System</strong> — Terminal output enhancements</summary><br>

- Uses `tput` to generate ANSI escape codes
- Makes messages more readable (green success, red errors, blue info)

Preview:
```bash
$(shell tput setaf 2)   # green
$(shell tput setaf 1)   # red
$(shell tput bold)      # bold
$(shell tput sgr0)      # reset
```

</details>

---