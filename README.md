# Weenix Kernel Demo

This repository highlights my **2-person team’s** implementation work on **Weenix**, a Unix-like teaching kernel, completed in **CSCI 402 (Operating Systems) at USC**.

The full kernel source is not included due to course policy. This repo focuses on:
- feature summary
- screenshots and animated demos
- validation/stress test outputs

If you would like access to the source code, please reach out by email: **dhirajssh@gmail.com**

## Project Scope

This was a semester-long project completed by a **2-person team**, organized into three major kernel areas:
- Processes and Threads
- Virtual File System (VFS)
- Virtual Memory

## Implemented Features

### Processes and Threads
- Process lifecycle support (`fork`, `wait`, exit paths)
- Thread scheduling and synchronization
- Mutexes and wait queues

### Virtual File System (VFS)
- Core file syscalls: `open`, `close`, `read`, `write`
- Per-process file descriptor tables
- Device file support

### Virtual Memory
- Page fault handling
- `mmap()` and `brk()` support
- Copy-on-write with full `fork()` pipeline

## Demo Gallery

### Shell and Command Execution

#### User shell
![User shell](assets/user_shell.jpeg)

#### User shell `help`
![User shell help](assets/help.jpeg)

#### User shell `cat`
![User shell cat](assets/cat.jpeg)

#### Kernel shell `help`
![Kernel shell help](assets/kshell_help.jpeg)

#### User shell `ls`
![User shell ls](assets/ls.jpeg)

#### User shell `stat`
![User shell stat](assets/stat.jpeg)

### Threading and Process Tests

#### `faber_thread_tests`
![Faber thread tests](assets/faber_thread_tests.gif)

#### `fork-and-wait`
![Fork and wait](assets/fork_and_wait.jpeg)

#### `forkbomb` (up to 250 child threads)
![Forkbomb 250](assets/forkbomb250.gif)

#### `forkbomb` (up to 500 child threads)
![Forkbomb 500](assets/forkbomb500.gif)

### Memory and Stress Tests

#### `memtest`
![Memtest](assets/memtest.jpeg)

#### `eatmem`
![Eatmem](assets/eatmem.gif)

#### `stresstest`
![Stresstest](assets/stress.gif)

#### VFS test output
![VFS test](assets/vfstest.jpeg)

## Contact

Dhiraj Shah  
Email: dhirajssh@gmail.com
