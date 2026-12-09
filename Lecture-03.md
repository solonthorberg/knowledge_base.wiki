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
* Bash – POSIX sh with extra features (arrays, [[ ]]). Default on most Linux systems.
* Zsh – similar language to Bash but with more configuration options. Default on macOS.

The Windows family
* Same idea as Unix shells but different pipelines.
* PowerShell – administration shell. Pipes carry .NET objects instead of text.
* CMD – legacy Windows command prompt, unmaintained but not deprecated.
* WSL – Windows Subsystem for Linux. Allows Bash/Zsh to run inside a Linux system within Windows.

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

### More advanced Commands

#### Pipes - The Glue of the Command Line
A mechanism that connect the output of one program to the input of another.

Example: cat notes.txt | wc -l
This counts the lines in notes.txt

#### Redirection: <, >, >>, 2>, tee
Redirection sends a command's input or output to a file instead of the terminal.

- `<`: reads input from a file. Example: `wc -l < notes.txt` counts the lines in `notes.txt`.
- `>`: writes output to a file, overwriting it. Example: `ls -l > files.txt` saves the listing to `files.txt`.
- `>>`: appends output to the end of a file. Example: `date >> log.txt` adds the current date to `log.txt`.
- `2>`: redirects error messages (stderr). Example: `find / -name "X" 2> errors.txt` saves the permission errors to `errors.txt`.
- `tee`: writes output to the screen and a file at once. Example: `ls -l | tee files.txt` shows the listing and saves it to `files.txt`. Add `-a` (`tee -a`) to append instead of overwrite.

AT PAGE 10 OUT OF 50 
REST UNFINISHED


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









