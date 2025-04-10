# 🧪 Testing & Debugging

<details>
<summary><strong>Testing Suite</strong> — Bash Comparison Framework</summary><br>

**Scripts Involved**:<br>
- `run_bash.sh` — Executes each test command in Bash, stores cleaned output<br>
- `run_minishell.sh` — Executes each command with `./minishell`, formats output identically<br>
- `generate_summary_diff.py` — Compares both outputs and generates a readable diff report<br><br>

**Directory Structure**:
```
results/
├── bash/        # Output from bash -c
├── minishell/   # Output from ./minishell
├── diff/        # Unified diff of the two
└── diff_summary.txt
```

**Test Case Format**:<br>
- Defined in `test_cases.txt`<br>
- Ignores lines starting with `#` (comments)<br>
- Each line is one command to test<br><br>

**Diff Output**:<br>
- Includes Bash vs Minishell side-by-side results<br>
- Highlights mismatches<br>
- Helps locate syntax errors, whitespace issues, or unexpected return codes<br>

</details>

<details>
<summary><strong>Sample Test Flow</strong> — End-to-End for <code>echo $HOME</code></summary><br>

```bash
# Line from test_cases.txt
echo $HOME

# Step 1: Bash Output
bash -c "echo \$HOME" > results/bash/test1.out

# Step 2: Minishell Output
./minishell <<< "echo \$HOME" > results/minishell/test1.out

# Step 3: Diff
diff results/bash/test1.out results/minishell/test1.out > results/diff/test1.diff

# Step 4: Summary Entry
===== Test 1 =====
Command: echo $HOME

--- Minishell Output ---
/Users/username

--- Bash Output ---
/Users/username

--- Diff ---
(no output means identical)
```
</details>
</details>

> Usage: **make** on the tester directory.