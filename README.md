# Linux-Terminal

A small Linux-style terminal in C++ with its own simulated file system. Folders and files are not created on your disk: they live inside a single file, `sfs.bin`, organised with a super block, inodes and data blocks. It starts empty each time you run it.

## Commands

| Command | What it does |
|---|---|
| `ls` | Lists the current folder |
| `cd <folder>` | Moves into a folder |
| `mkdir <name>` | Creates a folder |
| `mkfile <name>` | Creates a text file |
| `cat <file>` | Shows a text file |
| `lsrec` | Lists everything from the root down |
| `exit` | Quits |

## Run it

```
g++ terminal.cpp -o terminal
./terminal
```
