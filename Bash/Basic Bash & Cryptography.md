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


The following commands allowed me to -
1. **mkdir -p ~/bash-lab** - checks if directory already exists, created a parent folder, makes a new directory named bash-lab.
2. **cd ~/bash-lab** - changed the folder I am currently editing in to the new bash-lab folder.
3. **echo 'first line' > notes.txt / echo 'second line' >> notes.txt** - echo prints out the text, > creates the file or overrides what is in it, >> adds onto the end.
4. **cat notes.txt** - shows what in inside the file.
5. **cp notes.txt backup.txt** - copies contents of notes.txt into a new file named backup.txt.
6. **mv backup.txt old-notes.txt** - moves/renames the file from backup-txt to old-notes.txt.
7. **rm -i old-notes.txt** - removes the file, **-i** asks first. Enter y to delete or n to keep.

## Search and Combine
_~continued_

<img width="650" height="594" alt="image" src="https://github.com/user-attachments/assets/65e78784-3642-4169-bb5b-ff9a557ef0e5" />

These commands further allowed me to -
1. **grep 'second' notes.txt** - shows only the lines containing the string 'second'.
2. **cat notes.txt | wc -l** - prints the word count but specifically (-l) lines only.
3. **history | tail -n 20** - prints the command history up to the 20th line.

## Permission and Scripts
_~continued_

<img width="651" height="404" alt="image" src="https://github.com/user-attachments/assets/ca6d1fe8-4ca0-4db8-a15a-4bf553a8b919" />

The final commands allowed me to -
1. **echo 'echo "Hello from Bash"' > hello.sh** - created a new script 'echo "Hello from Bash" into a new file called hello.sh.
2. **ls - l hello.sh** - shows the permissions of the hello.sh file in owner, group, others format.
3. **chmod u+x hello.sh** - changes permissions for the user group to execute the hello.sh file.
4. **ls - l hello.sh** - shows the list again to verify the new changes made to the file.
5. **./hello.sh** - runs the script, ./ signifies current folder.

## Bash Summary

- Learned how to list, create, change, edit, copy, and delete directories and files.
- Basic navigation of the Ubuntu Bash terminal.
- Run basic scripts and changed permissions files.

# Cryptography
## Section Overview

In this section I will practice using the OpenSSL Toolkit to create a key pair and CSR, and use hashing to detect changes.

What is OpenSSL?
 
OpenSSL is a linux toolkit that can be run directly in the shell terminal to create private keys and CSR's(Certificate Signing Request), encrypt and decrypt files, and calculate hashes.

## Create Key and CSR

<img width="1084" height="888" alt="image" src="https://github.com/user-attachments/assets/9adae0bc-e707-439c-8e17-21a2807464c7" />

Here's what I did -
1. **mkdir -p ~/cryptography/screenshots** - Created a new directory named cryptography with parent file and screenshots inside it.
2. **cd ~/cryptography** - changed the folder I am in to the new cryptography file.
3. **openssl req -new -newkey rsa:2048 -keyout my.key -out my.csr** - Lets go through each command
    - **openssl req** - is OpenSSL's tool for certificate requests.
    - **-new** - prompt a new request.
    - **-newkey rsa:2048** - generate a new 2048 RSA key pair.
    - **-keyout my.key** - saves the key privately as my.key.
    - **-out my.csr** - saves the request.

Next we want to ask for a passphrase to protect the newly created key.

<img width="952" height="923" alt="image" src="https://github.com/user-attachments/assets/e35ad3c5-5c96-4464-beda-488b80069bc8" />

4. **openssl req -in my.csr -noout -text -verify** -
    - **-in my.csr** - reads the request.
    - **-noout** - hides the encoded block
    - **-text** - prints out request as a readable text form.
    - **-verify** - checks the signature to verify that the request was signed by the matching private key and hasn't been altered.

## Test Hashing

<img width="914" height="269" alt="image" src="https://github.com/user-attachments/assets/1dcedf22-8ca2-4b4e-a7cd-74ece9d42fde" />

1. **echo 'hello' > note.txt** - writes hello in a file
2. **sha256sum note.txt | tee hashes.txt** - calculates the files SHA-256 hash, shown as 64 characters and saves it to hashes.txt
3. **echo 'hellp' > note.txt** - overwrites text in note.txt file from 'hello' to 'hellp'.
4. **sha256sum note.txt | tee -a hashes.txt** - recalculates the files SHA-256 hash, shown as 64 characters and appends the new hash to hashes.txt so that the previously saved hash isn't overwritten.
5. **cat hashes.txt** - prints out both results saved to the hashes.txt file for easy comparison.

## Basic Cryptography Summary

- Learned how to use the OpenSSL Toolkit to create an RSA key pair and save it privately.
- Verified that the CSR's signature matches the public key, to show it hasn't been altered
- Learned how to print the 256 character fingerprint of a file, then print, save, and append outputs to files.
