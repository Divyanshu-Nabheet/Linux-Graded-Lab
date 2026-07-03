## Command 1

### Command
bash: echo "This is the original file." > original.txt
bash: cat original.txt

### Observation
I created a new text file named original.txt and used the `echo` command to insert a single sentence into it. The `cat` command successfully verified that the text was written inside the file.

## Command 2

### Command
bash: ln original.txt hardlink.txt
bash: ln -s original.txt symlink.txt

### Observation
I successfully created two types of links. The `ln` command created a direct hard link, while adding the `-s` flag created a symbolic (soft) link pointing to the original file.

## Command 3

### Command
bash: ls -li

### Observation
This command listed the files along with their inode numbers. I observed that the original file and the hard link shared the exact same inode number, proving they point to the same data. The symbolic link had a completely different inode number.

## Command 4

### Command
bash: stat (on all three files)

### Observation
By running the `stat` command on each file, I gathered detailed metadata. I observed the links count, file sizes, and timestamps. It clearly showed that the symlink was just a small file pointing to the original text file.

## Command 5

### Command
bash: rm original.txt
bash: cat hardlink.txt
bash: cat symlink.txt

### Observation
After deleting the original file using `rm`, I tested both links. The hard link still successfully displayed the text data because the data blocks were intact. However, the symbolic link returned a "No such file" error because its target path was destroyed.
