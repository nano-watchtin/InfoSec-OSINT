# InfoSec + OSINT + Digital Forensics 
Here I will teach how to design certain ethical hacking tools used for Stego, OSINT, and forensics, for educational/authorized use ONLY. 



Why would you want to learn these skills? 
1. Your own internet safety and security.
2. For anyone in cybersecurity, there crucial to understand and know how to use safely. 
3. It can teach you more about how computers work (especially for RE). 

## What is InfoSec?

Infosec is the act of protecting sensitive data using tools, best practice, and more. The idea is to protect certain data from possible cyberattacks and exploitation. In this README.md I will specifically be talking about InfoSec related to personal security _though, most of the skills learned here will also be useful in the workspace_. 

### Best practice for protecting your digital information. 

#### How to use a Virtual Machine (VM)

Download **Oracle Virtual box**: https://www.virtualbox.org/ 

Once you have made it to the virtual box website choose the version made for you device.
![Download page for Virtualbox](Screenshot_2026-12-30_00-43-15.png)

Choose a Operating system and distributions. 
I personally recommend doing some research yourself before deciding on a distro or OS, though I have some recommendations:
1. (Linux) Ubuntu, one of the most common Linux distros, easy for people starting out.
2. (Linux) Kali, Tails, or Parrot: These are better for ethical hacking, Pen testing and privacy.
3. (sel4) Secure, microkernel OS.

Once you have chosen the version you want and downloaded the ISO file go to the Virtual box home page and click the new icon. Here you will you choose the compute specifications of your virtual machine.
![VM Config page](images.jpeg)


When choosing the specs for your VM keep in mind **WHAT** you plan to use it for. The bare minimum specs I recommend are 8 gigabytes of ram, and at least 25 gigabytes of storage. You will also need to choose a Password for your new VM, keep this in physical writing, not on your home device. 

Once you set up your VM, you can start messing around with your options, apps or configs. One thing I absolutely recommend is using the terminal and learning some commands for your dedicated OS. 

Commands for Linux:
1. `mkdir` This command makes a directory.
2. `touch` This command makes a file. Example: `touch file.txt`.
3. `rm` Removes a file.
4. `cp` Copies a file to another location or file.
5. `ls` Lists all files in your current directory location.
6. `ls -la` Lists all files and there features and information.
7. `chmod +x` Gives a file executable permissions.
8. `./file.py` Runs a file named file.py (can run any file with executable permissions, depending on file type).
9. `grep` Searches for a certain key word for phrase. Example: `grep -rEw "flag|pass" data/loginfo`. I recommend doing more research into the grep commands list, as it will appear again in the Stego and Forensics sections.
10. `clear` Clears the terminal.
11. `file` Downloadable with `sudo apt update && sudo apt install file` gives information on true file type.
12. `sudo` Used with commands needing elevated permissions, needs root password.
13. `apt install && apt install` Used to install or update packages.
14. `cd` Change your current directory. `cd ..` goes back one directory, `cd /home/data/systems` would take you to a directory called systems.
15. `cat` Used to grab and read a file. You need to be in the directory or include the directory path.
16. `--help` Used to get more information on a certain commands.  


This list is the absolute bare minimum to get you started with Linux, for other commands refer to the cheat sheets and repositories below. 
https://medium.com/@teerup.mirrey20/bash-scripting-cheatsheet-733fffc05fd9


### What is OSINT

### How to utilize Steganography

While stego is not a guarantee to protect your information, when paired with cryptography it makes protecting your information and keeping it hidden far easier. 


