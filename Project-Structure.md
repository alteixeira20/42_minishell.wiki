# Project Structure

This document explains the source code organization of the `minishell` project.

> ## Root Directory

```
minishell/
├── src/
│   ├── main.c
│   ├── init/
│   ├── parser/
│   ├── tokenizer/
│   ├── env/
│   ├── exec/
│   ├── builtins/
│   ├── redirects/
│   ├── error/
│   └── free/
├── libft/
└── Makefile
```

> ## Folders

| Folder       | Description |
|--------------|-------------|
| `src/`       | All project source code |
| `main.c`     | Entry point with main loop and user input handling |
| `init/`      | Shell and environment initialization |
| `parser/`    | Syntax-level parsing logic |
| `tokenizer/` | Lexical analysis and token creation |
| `env/`       | Environment variable get/set utilities |
| `exec/`      | Command execution logic and pipelines |
| `builtins/`  | Builtin commands like `cd`, `export`, `env` |
| `redirects/` | Redirection handling |
| `error/`     | Error printing and exit helpers |
| `free/`      | Memory cleanup helpers |