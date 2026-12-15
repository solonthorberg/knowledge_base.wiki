# Lecture 04


## What is an Operating System (OS)?

An operating system is the software that manages the computer's hardware and acts as a bridge between hardware and applications.

* Kernel: The core of the OS, has direct access to hardware and memory.
* Kernel Mode (Ring 0): Full access and privileges.
* User Mode (Ring 3): Limited access, where normal applications run.
* System Calls: How applications request services from the OS.
* Isolation: Keeps processes separate so one process doesn't interfere with another.

## Main functions of an OS

* Process management: Manages running programs and decides which process gets to use the CPU.
* Context switching: Switching between processes by saving and loading their states.
* Memory management: Gives each process its own virtual memory space and protects it from other processes.
* Segfault: Happens when a process tries to access invalid memory.
* I/O management: Manages communication with hardware. Interrupts notify the CPU when hardware is ready.
* File systems: Organize data into files and folders and manage permissions.

## Example of OS
* Linux/Unix: Based on the idea that everything is a file. Uses text files for configuration.
* Windows: Uses the Registry to store system configurations.
* macOS: Based on Unix and uses the Darwin operating system core.

## OS security

The OS controls who can access resources and what they are allowed to do.

* TCB (Trusted Computing Base): Everything responsible for enforcing the system's security policy.
* Authentication: Who are you?
* Authorization: What are you allowed to do?
* Complete mediation: Checking permissions every time access is requested.
* Hashing: Passwords should be stored as hashes instead of plain text.
* DAC (Discretionary Access Control): The file owner decides the permissions.
* MAC (Mandatory Access Control): The system policy decides the permissions.
* Principle of Least Privilege: Only give users and processes the permissions they actually need. This limits the damage if something gets hacked.

## Vulnerabilities and Attacks

* Buffer overflow
* TOCTOU
* Command Injection
* Priviledge escalation
* Kernel exploit
* Rootkit
* Zero-day

## Defences

- ASLR: Randomizes memory addresses.
- DEP/NX: Prevents code from running in certain memory areas.
- Defense in depth: Using multiple layers of security.

## File Permissions 

* r - read - number 4
* w - write - number 2
* x - execute - number 1

## Linux commands

* sudo - Run commands with elevated privileges
* sudo -l - Show allowed sudo commands
* chmod - Change file permissions
* chown - Change file ownership
* ls -l - Show file permissions
* passwd - Change password
* ps aux - Show running processes
* top - Monitor processes in real time
* kill - Terminate a process
* systemctl - Manage system services
* journalctl - View system logs
* crontab - Manage scheduled tasks

---------------------------------------------------------------------------------------------------
## Further Studies



