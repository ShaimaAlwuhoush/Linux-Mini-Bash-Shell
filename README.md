# Linux Mini Shell (C)

A small Unix-like shell written in C (`mini_shell.c`). It reads a command line, forks a child process, and runs the program with `execvp`.

## Features

- Runs external programs and reports the child's exit status or the signal that killed it
- Background jobs with a trailing `&`, reported when they finish
- Built-in commands: `pid`, `ppid`, `cd [dir]`, `pwd`, `set VAR value` (or `set VAR` to unset), `get VAR`, `exit`
- Custom prompt with `-p "prompt> "` (default prompt: `451sh> `)

## Build and run

```bash
gcc -Wall -o mini_shell mini_shell.c
./mini_shell
./mini_shell -p "myshell> "
```

## Known limitations

- Arguments are split on spaces only (no quoting, pipes, or redirection)
- A blank line prints an error instead of being ignored
- At most 64 background jobs are tracked
