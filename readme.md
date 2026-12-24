# mtrace: a mini `strace` for Linux

Attach to a running Linux process and watch its system calls live, from an interactive terminal menu. Written in C with `ptrace` and `ncurses`.

![C](https://img.shields.io/badge/C-555555?logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-x86--64-FCC624?logo=linux&logoColor=black)
![ncurses](https://img.shields.io/badge/UI-ncurses-2b7489)

![mtrace category filter menu](docs/images/filters.png)

## Features

- Trace a process by **PID** or by **name** (the newest match is used)
- Filter by category: File I/O, Process, Memory, IPC, Signals, Time, Security, Scheduler
- Live output with system call numbers and names
- A timestamped log file for every session
- Press `q` at any time to detach

## Quick start

On Ubuntu or Debian:

```bash
sudo apt install build-essential libncurses-dev
git clone https://github.com/RED-Mushaf-Ali-Mir/Custom-Process-Tracer-With-Ptrace-Mtrace-.git
cd Custom-Process-Tracer-With-Ptrace-Mtrace-
make
sudo ./mtrace.exe
```

Run it from the project folder, because logs are written to `LogsFolder/`. The program is a normal Linux executable, even though its name ends in `.exe`.

> [!TIP]
> `sudo` is needed on most systems because Linux limits which processes you may trace (`kernel.yama.ptrace_scope`).

To try it safely, start a harmless process in another terminal and trace the PID it prints:

```bash
bash -c 'echo $$; while true; do date > /dev/null; sleep 1; done'
```

## Controls

| Key | Action |
|---|---|
| `↑` / `↓` | Move |
| `Enter` | Select or confirm |
| `Space` | Turn a category on or off |
| `q` | Quit the menu, cancel, or detach while tracing |

## Example output

Tracing a shell loop with the File I/O and Process filters on:

<img src="docs/images/trace.png" alt="Live trace showing wait4 and clone system calls" width="300">

Each call appears twice because `ptrace` stops the process when it enters the kernel and again when it returns.

Each session is also saved as `LogsFolder/Trace_<date>__<time>.log`. For example:

```text
=== Syscall Trace Session ===
PID: 3749
Started: Sun May 10 21:47:15 2026
=============================

[21:47:15] syscall #0     read
[21:47:15] syscall #202   futex
```

## How it works

```mermaid
flowchart TD
    A[Choose a process and filters] --> B["PTRACE_ATTACH"]
    B --> C["PTRACE_GETREGS<br/>read the syscall number from orig_rax"]
    C --> D{Matches the filter?}
    D -- yes --> E[Print and log it]
    D -- no --> F
    E --> F["PTRACE_SYSCALL<br/>run to the next syscall stop"]
    F --> G{q pressed or process ended?}
    G -- no --> C
    G -- yes --> H["PTRACE_DETACH"]
```

## Project structure

```
src/
  main.c          program entry
  shell.c         loop: show the menu, then trace
  Ptracer.c       attach, read registers, step between system calls
  SysCalls.c      system call number → name
  Filter.c        category lists and matching
  TUI.c           ncurses menus
  logs.c          log files
include/          headers
LogsFolder/       your traces (created when you run it, git-ignored)
TESTtracee.c      small program to trace
Makefile
```

## Known limits

- x86-64 Linux only.
- Shows system call names, not their arguments or return values.
- Signals sent to the traced process are not passed on while it is being traced.
- Tracing slows the target down, especially when it makes many system calls.

## Ideas for later

- [ ] Decode arguments, such as file names
- [ ] Show return values, and join entry and exit into one line
- [ ] Forward signals to the traced process
- [ ] Follow child processes and threads

## What we learned

System calls, process tracing, signals, CPU registers, raw terminal input, and the line between user mode and kernel mode. There is also a write-up: [Mtrace: watching a process talk to the kernel](https://red-mushaf-ali-mir.github.io/posts/mini-strace.html).

## Authors

- Mushaf Ali Mir
- Muhammad Mujtaba Chohan
- Sherjeel Ahmed

Built for an Operating Systems course, for educational use.

## References

- [ptrace(2) manual page](https://man7.org/linux/man-pages/man2/ptrace.2.html)
- [NCURSES HOWTO](https://profs.info.uaic.ro/sabin.buraga/teach/courses/net/docs/NCURSES.html#menu_basics)
- [Oracle: tracing the ptrace](https://blogs.oracle.com/linux/tracing-the-ptrace)
- [Open Source For You: tracing processes with ptrace](https://www.opensourceforu.com/2023/09/tracing-processes-with-ptrace-system-call/)
- [Stack Overflow: ptrace without stopping the process](https://stackoverflow.com/questions/38676995/linux-is-there-a-way-to-use-ptrace-without-stopping-pausing-the-process-sigsto)
