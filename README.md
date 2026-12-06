# Minishell

![Language: C](https://img.shields.io/badge/language-C-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![42 School](https://img.shields.io/badge/42-school%20project-black)

A small bash-like Unix shell written in C: prompt, parsing, pipes, redirections, heredocs, expansion and built-ins.

## About

`minishell` is a 42 school project. The subject asks for a shell that behaves like bash for a defined subset of
features: reading a command line with GNU Readline, splitting it into tokens, parsing it into commands, and
executing them with the right file descriptors and environment.

## Features

- **Interactive prompt** (`minishell> `) with history through GNU Readline.
- **Built-in commands:** `cd`, `echo`, `env`, `exit`, `export`, `pwd`, `unset`.
- **External commands** found through `$PATH` or run by explicit path.
- **Pipes** (`|`) and **redirections**: `<`, `>`, `>>` and heredoc `<<`.
- **Quoting and expansion:** single and double quotes, `$VAR` and `$?`.
- **Signals:** `Ctrl+C` returns to a fresh prompt, `Ctrl+\` is ignored at the prompt, and `Ctrl+D` on an empty line
  exits the shell. Signals also behave appropriately while a command or heredoc is running.
- Written to the 42 Norm; a `readline.supp` Valgrind suppression file is included to ignore Readline's own leaks.

## How it works

The input line goes through a pipeline of separate stages, each in its own module under `src/`:

1. `lexer/`: splits the line into tokens (words, pipes, redirection operators) while respecting quotes.
2. `parser/`: validates syntax and builds a list of commands with their arguments and redirections.
3. `expander/`: performs variable expansion (`$VAR`, `$?`) and quote removal on arguments and redirection targets.
4. `exec/`: sets up heredocs, pipes and redirections, then runs built-ins or forks and `execve`s external commands.
5. `env/` and `builtins/`: environment handling and the built-in commands.

## Tech stack

- C, compiled with `cc -Wall -Wextra -Werror`
- GNU Readline, a personal `libft` (bundled in `libft/`)
- Make

## Build

Requires a Unix-like system with the GNU Readline development headers installed (the Makefile includes
`/usr/include/readline` and links with `-lreadline`).

```sh
git clone https://github.com/batuhankiskac/Minishell.git
cd Minishell
make
```

This produces the `minishell` binary.

## Usage

```sh
./minishell
```

```sh
minishell> echo Hello, World!
Hello, World!
minishell> export NAME=Batuhan
minishell> echo $NAME
Batuhan
minishell> ls -l | grep minishell > result.txt
```

Use the `exit` command or `Ctrl+D` to quit.

## Project structure

```
include/minishell.h   types and prototypes
src/main/             entry point and the read-eval loop
src/lexer/            tokenizer
src/parser/           command and redirection parsing
src/expander/         variable expansion and quote handling
src/exec/             execution, pipes, redirections, heredocs, PATH lookup
src/builtins/         cd, echo, env, exit, export, pwd, unset
src/env/              environment storage and helpers
src/signals/          signal handling
src/utils/            cleanup, errors, wait helpers
libft/                support library
readline.supp         Valgrind suppressions for Readline
```

## Credits

Most of the code was written by Batuhan Kıskaç. The commit history also shows contributions from
**Ömer Faruk Kuzu** (a re-upload of project files in May 2025) and **melihgoz** (a quote-handling fix in June 2025).

## License

Released under the [MIT License](LICENSE).
