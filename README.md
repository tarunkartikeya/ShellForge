# ShellForge

![C](https://img.shields.io/badge/C-C11-A8B9CC?logo=c&logoColor=black)
![GNU Readline](https://img.shields.io/badge/Library-GNU%20Readline-222222)
![Status](https://img.shields.io/badge/Status-Milestone%201%20(Echo%20REPL)-yellow)

ShellForge is an early **Milestone 1** prototype of an interactive Unix-style command shell written in C11 using GNU Readline. In its current state (`commit 16a43e6`), it implements an interactive prompt loop, in-memory command history, `history` and `exit` built-ins, and input echoing.

> **Important Scope Note:** External command execution (`fork`/`execvp`/`waitpid`), pipelines, I/O redirection, job control, and signals are **not yet implemented** in this commit. The README reflects only the verified code currently in the repository.

---

## Key Features (Currently Implemented)

- **Interactive REPL Prompt (`src/main.c`):** Displays a startup banner and reads commands via `readline("shellforge$ ")` with GNU Readline line-editing support.
- **Graceful Exit & Empty-Line Handling:** Handles `EOF` (`Ctrl+D`) cleanly, frees empty lines without recording them, and exits on the `exit` built-in.
- **In-Memory History (`src/history.c`, `include/history.h`):** Calls `using_history()`, records entered lines with `add_history()`, and implements the `history` built-in printing 1-based (`i + history_base`) entries from `history_list()`.
- **Command Echo:** Echoes non-built-in input lines back to stdout (`YOU ENTERED : <line>`).
- **Strict Compiler Warnings (`makefile`):** Built with `-Wall -Wextra -std=c11`.

---

## Technology Stack

- **Language:** C11 (`gcc`)
- **Headers & Libraries:** Standard C (`<stdio.h>`, `<stdlib.h>`, `<string.h>`), GNU Readline (`<readline/readline.h>`, `<readline/history.h>`, `-lreadline`)
- **Build System:** GNU Make (`makefile`)

*No direct POSIX process/pipe syscalls (`fork`, `exec*`, `wait*`, `pipe`, `dup2`, `chdir`) are used yet.*

---

## Architecture

```mermaid
flowchart TD
    Start["main() -> startup banner & using_history()"]
    Loop["readline('shellforge$ ')"]
    EOF{"line == NULL?"}
    Empty{"empty line?"}
    Hist{"strcmp == 'history'?"}
    Add["add_history(line) + echo line"]
    Exit{"strcmp == 'exit'?"}
    Print["print_history() (src/history.c)"]
    Free["free(line)"]
    End["Return 0"]

    Start --> Loop
    Loop --> EOF
    EOF -- Yes --> End
    EOF -- No --> Empty
    Empty -- Yes --> Free --> Loop
    Empty -- No --> Hist
    Hist -- Yes --> Print --> Free
    Hist -- No --> Add --> Exit
    Exit -- Yes --> Free2["free(line)"] --> End
    Exit -- No --> Free
```

---

## Project Structure

```text
ShellForge/
├── include/
│   └── history.h              # Declares print_history(void)
├── src/
│   ├── history.c              # Iterates GNU Readline history_list()
│   └── main.c                 # REPL loop and built-in dispatch
├── makefile                   # gcc -Wall -Wextra -std=c11 -Iinclude src/*.c -lreadline
└── shellforge                 # Precompiled ELF64 x86-64 Linux binary (should be untracked)
```

---

## Prerequisites

- **OS:** Linux/POSIX (or macOS with Homebrew `readline`, or Windows via WSL/MSYS2)
- **Tools:** `gcc`, `make`, GNU Readline development headers (`libreadline-dev` on Debian/Ubuntu)

---

## Installation and Setup

```bash
git clone https://github.com/tarunkartikeya/ShellForge.git
cd ShellForge
make
./shellforge
```

To remove the built binary:

```bash
make clean
```

---

## Environment Variables

None required.

---

## Testing and Validation

- **Automated Tests:** None.
- **Audit Execution Note:** Compilation and execution were **not run** during this audit because `gcc` / GNU Readline were not installed in the Windows audit environment. All documentation is strictly source-code verified.

---

## Known Limitations

- **Echo-only prototype:** Does not parse arguments, spawn child processes, execute system binaries, pipe commands, redirect I/O, or handle job control/signals.
- **History quirks:** `history` does not record itself (`continue` precedes `add_history()`), while `exit` is appended to history right before terminating. History is in-memory only (not saved across sessions).
- **Hygiene:** A precompiled x86-64 ELF binary (`shellforge`) is committed at the repository root, and `.gitignore` is missing.

---

## Future Improvements (Planned Milestones)

- Implement whitespace/quote tokenization and external command execution via `fork()`, `execvp()`, and `waitpid()`.
- Add built-ins (`cd`, `pwd`, `export`, `clear`) and persistent history file loading/saving.
- Implement piping (`pipe`, `dup2`), I/O redirection (`<`, `>`, `>>`), background jobs, and `SIGINT`/`SIGTSTP` signal handling.
- Remove the tracked `shellforge` binary, add a `.gitignore`, and write automated smoke tests.

---

## Contributors

- **Bhavana Tarun Bala Anjani Kartikeya** (`tarunkartikeya` / `klu-2500030890`) — sole contributor in git history (1 commit).

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the author until a license is added.
