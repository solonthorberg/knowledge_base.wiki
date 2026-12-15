## Lecture 3

## CLI = Command line - allows user to interact with a computer by entering text-based commands, 

## GUI is communication with a computer graphical

History 

*1950 - batch: cards in, printed output hours later. nothing to type at
*1960s-1980s - terminal: time-sharing; unix (1969) added the shell and pipe
*1980s-90s - GUI : windows, icons, menus
*2000s-now - the CLI returns

## Why use command line?

* it composes - small tools joined with pipes
* it is complete 
* it is repeatable - it runs the same way again
* it is where the work is

Different CLI's

The Unix family
* One shell language, several different shells.

The Windows family
* Same idea as Unix shells but different pipelines.
* PowerShell – administration shell. Pipes carry .NET objects instead of text.

Not shells

* Cloud CLIs – aws, az.
* Language REPLs – python, node.
* REPL = Read-Eval-Print Loop.

## Useful commands

* pwd – print current working directory.
* ls – list files.
* ls -a – list files including hidden files.
* cd – change directory.
* touch file – create a file.
* cp – copy files.
* mv – move or rename files.
* rm – delete files.
* rm -rf – force recursive deletion.
* man <command> – show the manual for a command.
* history – show previously executed commands.
* CTRL + R – reverse search through command history.
* TAB – autocomplete.

## Reading and searching

* cat – read file contents.
* less – pager, allows scrolling through content.
* head -n 10 – show first 10 lines.
* tail -n 10 – show last 10 lines.
* tail -f – follow live changes to a file (live logs).
* grep "txt" – search for text.
* find . -name "X" – find files by name.
* grep -R "txt" – recursively search files by content.
* sort - sorts lines of text.
* uniq - Removes adjacent duplicate lines.
* cut - extracts specific fields from text.
* awk - extracts & processes columns of text. 
* sed - searches&replaces text using patterns.
* tr - replaces or deletes individual characters.
* strings - extracts readable text from binary files.
* jq - extracts and proc esses JSON data.
* tee - displays output while saving it to file.

## File permissions and priviledges

* Chmod - changes file read, write and execute/change permissions. 
* Chown - changes the owner of file.
* Sudo - ex ecutes cmd with elevated privileges.
* Sudo -l - lists cmds the user is permitted to run using sudo. 
* Passwd - changes user's password.
* getfacl - displays file's access control list.
* setfacl - modifies file's access control list. 

## Operating System

* ps - displays running processes.
* top - displays running processes &resource usage in real time.
* kill - sends signal to process, usually to terminate it.
* systemc tl - starts, sto ps,manages system services.
* journalctl - reads Linux system & service logs. 
* ditctl - configures Linux security auditing.
* crontab - creates and manages commands that run automatically at sche duled times.

## Networking

* ping - tests whether network host is reachable using ICMP.
* traceroute - sh ows the network path to destination.
* nmap - discovers network hosts, open ports, running serv ices.
* dig - queries DNS records.
* nslookup - looks up DNS information.
* whois - retrieves domain regis tration information.
* arp - displays/manages IP-to-MAC address mappings.
* ip addr - displays network interfaces&IP addresses.
* ip route - displays routing table.
* net stat - displays network connections and listening ports.
* tcpdump - captures & examines network packets.
* ssh - establishes encrypted connection to remote computer. 
* ssh - keygen-generates SSH public and private keys.
* ssh -L - cre ates a secure tunnel that forwards local port to remote destination.

## Security and virtualization
* sha256sum - calculates SHA-256 hash of data/file. 
* openssl - performs cryptographic operati ons&manages certificates.
* curl - sends HTTP requests&retrieves server responses.
* gobuster - disc overs hidden web directories&resources. 
* nikto - scans web servers for known security weak nes ses.
* sqlmap - automates SQL injection test ing.
* qemu - img-manages &converts virtual machine dis k images.
* podman - creates, runs and manages containers. 

### More advanced Commands

#### Pipes - The Glue of the Command Line
A mechanism that connect the output of one program to the input of another.

Example: cat notes.txt | wc -l
This counts the lines in notes.txt

---------------------------------------

Further Studies 

How can you prevent wildcard injection attacks,
such as the one with rm * shown in the slides?

You can prevent it with `rm -- *`, where the `--` stops any filename starting with `-` from being read as an option. It's also worth running `ls *` first to see what will be deleted.

The ”Curl | Bash” Problem: Find a recent example
of a supply-chain attack where a remote script was
compromised. If you must install software this way,
what specific steps should you take to verify the
script’s integrity before running it?

Principle of Least Privilege: Why is sudo safer
than logging in as root directly? Research the
concept of the ”Audit Trail” in system logs. How
does sudo help track who did what?









