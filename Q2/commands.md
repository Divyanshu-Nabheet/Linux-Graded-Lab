## Command 1

### Command
bash: mkdir ProjectWorkspace (and subdirectories)

### Observation
I used the `mkdir` command to create the main project directory and its subdirectories (Documents and Reports). This successfully established the required structured workspace for storing my project files.

## Command 2

### Command
bash: ls -R ProjectWorkspace

### Observation
The `ls -R` command was executed to recursively list the contents of the workspace. This verified that the Documents and Reports folders were successfully placed inside the main project directory.

## Command 3

### Command
bash: chmod 700 ProjectWorkspace

### Observation
I used the `chmod 700` command to restrict access to the workspace. This modified the permissions so that only the owner has read, write, and execute rights, completely locking out all other users and groups.

## Command 4

### Command
bash: ls -ld ProjectWorkspace

### Observation
Running `ls -ld` before and after the chmod command allowed me to observe the permission changes. I visually confirmed that the permissions successfully changed to 'drwx------', proving the folder is now completely secure.

## Command 5

### Command
bash: umask

### Output
0022

### Observation
The `umask` command displayed the default permission mask (0022) used by my Linux system. This value determines the default permissions automatically assigned to any new files or folders I create in the environment.
