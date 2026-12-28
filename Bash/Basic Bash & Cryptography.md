# Exploring Bash and Basic Cryptography

In this project I run Bash on Ubuntu Linux to familiarize myself with how different the Linux shell is to Windows shell.

## Project Information
- Learn how to navigate files using Bash Commands.
- Practice creating a pair and CSR, and use hashing to detect changes.

## Open Bash and Run Basic Cmds

To open bash, use the shortcut **Ctrl + Alt + t**

<img width="1914" height="1077" alt="image" src="https://github.com/user-attachments/assets/c633d088-18f7-4ea5-ac3d-531d709c3ead" />

Now that it is open, I will input a slurry of commands to create directories and files.

Below, I typed out **pwd** to show the absolute folder path that I am currently in, followed by **ls -la** to list out all files in the directory.

<img width="651" height="488" alt="image" src="https://github.com/user-attachments/assets/d8df9292-93ef-488f-8a6d-eeaebb48f522" />

I used **-la** to specify that I wanted to format the list in (l) long format (permissions, owner, group, size, date modified), and (a) all files including hidden ones.

## Working with files
_~continued_

<img width="650" height="487" alt="image" src="https://github.com/user-attachments/assets/2b82916d-2cd8-4082-8ae5-479a76b70076" />


The following commands allowed me to
1. **mkdir -p ~/bash-lab** - checks if directory already exists, created a parent folder, makes a new directory named bash-lab.
2. **cd ~/bash-lab** - changed the folder I am currently editing in to the new bash-lab folder.
3. **echo 'first line' > notes.txt / echo 'second line' >> notes.txt** - echo prints out the text, > creates the file or overrides what is in it, >> adds onto the end.
4. **cat notes.txt** - shows what in inside the file
5. **cp notes.txt backup.txt** - copies contents of notes.txt into a new file named backup.txt
6. **mv backup.txt old-notes.txt** - moves/renames the file from backup-txt to old-notes.txt
7. **rm -i old-notes.txt** - removes the file, -i asks first. Enter y to delete or n to keep.

## Search and Combine
_~continued_

<img width="650" height="594" alt="image" src="https://github.com/user-attachments/assets/65e78784-3642-4169-bb5b-ff9a557ef0e5" />

These commands further allowed me to
1. **grep 'second' notes.txt** - shows only the lines containing the string 'second'.
2. **cat notes.txt | wc -l** - prints the word count but specifically (-l) lines only.
3. **history | tail -n 20** - prints the command history up to the 20th line.

## Permission and Scripts
_~continued_

<img width="651" height="404" alt="image" src="https://github.com/user-attachments/assets/ca6d1fe8-4ca0-4db8-a15a-4bf553a8b919" />

