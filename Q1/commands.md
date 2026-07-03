## Command 1

### Command
bash: id

### Output
uid=1000(divyanshu_nabheet) gid=1000(divyanshu_nabheet) groups=1000(divyanshu_nabheet),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev)

### Observation
The `id` command displays the User ID (UID), Group ID (GID), and all groups associated with the current user. This information helps verify user permissions and confirms my identity before accessing any secure company resources.

## Command 2

### Command
bash: echo $SHELL

### Output
/bin/bash

### Observation
The command displays the default shell assigned to the current user environment. The shell acts as the primary interface between the user and the Linux operating system. This confirms that I am actively using the standard bash environment.

## Command 3

### Command
bash: pwd

### Output
/home/divyanshu_nabheet/CLI-Graded-Assignment/Q1

### Observation
The `pwd` command prints the absolute path of the current working directory. It accurately helps verify the user's present location in the Linux file system. This ensures all my new files and reports are being saved in the correct workspace.

## Command 4

### Command
bash: ls -la

### Observation
The `ls -la` command lists all files and directories, including hidden system files, in a detailed format. It displays crucial metadata such as read/write permissions, ownership details, exact file sizes, and modification dates for complete workspace visibility.

## Command 5

### Command
bash: ping -c 4 google.com

### Observation
The `ping` command verifies network connectivity by sending exactly 4 ICMP packets to Google's server. Successful replies and 0% packet loss confirm that the Linux system has a stable and active internet connection, allowing it to communicate with external hosts.
