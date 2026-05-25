# 🧬 103.1 – Working on the Command Line (Enhanced LPIC-1 Version)

> 📘 **Topic objective:** understand how the Shell works, manipulate variables, execute commands, handle history, and interpret Bash behavior.
>
> 🎯 **LPIC-1 exam weight:** high – this is a foundational topic for almost all other sections.
>
> ⚠️ **Attention:** this is one of the topics that **MOST OFTEN APPEARS ON THE EXAM**. Most questions involve `echo`, variables, `PATH`, `export`, `type`, `env`, `unset`, and redirections.

---

## 🧠 What is the Shell

The **Shell** is the interface between the user and the Linux kernel.  
It interprets typed commands and executes programs, allowing you to:

* 📂 access files and directories;
* ⚙️ run external programs;
* 💬 configure variables and scripts;
* ⏻ shut down or reboot the system.

![[Pasted image 20250723063713.png]]

💡 **Analogy:** the Shell is like a language “interpreter” — you communicate with the system through it.

---

## ⚙️ Types of Shells

Main implementations available on Linux:

| Type           | Description                                                                  | Note                                                |
|----------------|------------------------------------------------------------------------------|-----------------------------------------------------|
| **Bash**       | *Bourne Again Shell* – an evolution of `sh`. Default on almost all distros.  | ✅ **Covered in LPIC-1**                            |
| **sh**         | Original Unix shell.                                                         | Simple, foundation for scripts.                     |
| **csh / tcsh** | Shell based on C syntax.                                                     | Less commonly used.                                 |
| **ksh**        | Korn Shell.                                                                  | Widely used in commercial systems (AIX, Solaris).   |

---

## 💬 Commands and Execution

### 🩶 `echo` – prints text on the screen

```bash
echo "Hello, world"
```

💡 It can also display the contents of variables:

```bash
echo $SHELL
```

> 🔍 Displays the current shell in use (example: `/bin/bash`)

⚠️ **COMMON EXAM TOPIC:** the command `echo` is written in **lowercase**.  
In LPIC exams, there have been trick questions asking “which command prints text” using “Echo” and “ECHO” as distractors.

---

### 🔍 Types of Commands

1. **Shell built-ins** – part of Bash itself (example: `cd`, `export`, `alias`, `echo`).
2. **External commands** – executables located in system directories (`/bin`, `/usr/bin`, etc.).
3. **Scripts** – logical sequences of commands interpreted by the Shell.

💡 To identify the type of a command:

```bash
type ls
```

* If it returns `/usr/bin/ls` → external command.
* If it returns `builtin` → Bash built-in command.
* If it returns `hashed` → cached command (optimized access).

⚠️ **COMMON EXAM TOPIC:** know the difference between **built-in** and **external** commands.  
The `type` command is used for this.
