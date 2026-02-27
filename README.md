# 🐚 Minishell

A minimal Unix shell implemented in C, inspired by **bash**.  
This project focuses on understanding process creation, inter-process communication, and command parsing/execution in a Unix-like operating system.

---

## 📌 Project Objectives

- Understand how shells create and manage child processes  
- Work with the `fork()` system call and process control primitives  
- Execute user commands and correctly handle errors  
- Implement pipes, redirections, and conditional operators  
- Manage environment variables and built-in commands  

---

## 🧠 Overview

A shell is a command-line interpreter that allows users to interact with the operating system.

This project implements a simplified Bash-like shell that supports:

- File system navigation  
- Running executables  
- Input/output redirection  
- Pipes  
- Sequential and parallel execution  
- Conditional execution  
- Environment variables  

---

## ⚙️ Features

### 📂 Built-in Commands

#### `cd` — Change Directory

Changes the current working directory.

```bash
> pwd
/home/student
> cd operating-systems/assignments/minishell
> pwd
/home/student/operating-systems/assignments/minishell
```
##🚀 Running Applications
The shell executes external programs using:
fork()
execvp() (or similar exec-family function)
wait() / waitpid()
Each command runs in a separate child process.

##🌍 Environment Variables
The minishell:
Inherits environment variables from the parent bash
Supports variable assignment
Expands variables using $VAR_NAME

##🛠 Build Instructions
From the src/ directory:
```bash
cd src
make
