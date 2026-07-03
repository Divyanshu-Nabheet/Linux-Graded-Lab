## Command 1

### Command
bash: lsblk

### Observation
I used the `lsblk` command to list all the block devices connected to the system. This successfully displayed the primary hard drives, their sizes, and partition structures, confirming that the storage hardware is active and recognized.

## Command 2

### Command
bash: df -h

### Observation
The `df -h` command was executed to check the mounted file systems. The `-h` flag made the output human-readable (in MB/GB). It clearly showed me the total size, used space, and available space for all partitions, helping me verify that no critical disks are full.

## Command 3

### Command
bash: du -sh ~

### Observation
I used the `du` (disk usage) command to estimate the file space usage. By adding `-sh ~`, it calculated and displayed a single, summarized value of the total space consumed by my specific home directory.

## Command 4

### Command
bash: df -i

### Observation
The `df -i` command was used to check the system's inode utilization instead of block usage. Inodes keep track of files, and if they run out, the system cannot create new files even if there is free disk space. The output confirmed that the system has plenty of free inodes.

## Command 5

### Command
bash: vi Storage_Assessment_Report.txt

### Observation
I successfully used the `vi` text editor to document my findings. I entered 'insert' mode to write the report, and then used the `:wq` command command to save the file and safely quit the editor.
