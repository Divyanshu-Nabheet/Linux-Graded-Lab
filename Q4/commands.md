## Command 1

### Command
bash: lsof | head

### Observation
I used the `lsof` command to list open files in the Linux system. Piped with `head`, it displayed the top results. This helps me understand which background processes are currently accessing which files.

## Command 2

### Command
bash: ls -l /proc/self/fd

### Observation
This command allowed me to inspect the file descriptors of my current terminal process. I clearly observed the standard file descriptors: 0 for input, 1 for normal output, and 2 for error output.

## Command 3

### Command
bash: echo "Linux I/O Test" > output.txt
bash: cat output.txt

### Observation
I successfully used the `>` operator to redirect a standard output message into a new text file instead of printing it on the screen. The `cat` command verified that the data was correctly logged inside the file.

## Command 4

### Command
bash: ls nonexistentfile 2> error.txt
bash: cat error.txt

### Observation
I intentionally searched for a fake file to generate an error. Using the `2>` operator, I redirected only the standard error (file descriptor 2) into `error.txt`. This proves how Linux can separate error logs from normal logs.

## Command 5

### Command
bash: ulimit -a

### Observation
The `ulimit -a` command displayed all the resource limits applied to my current shell session. I observed limits like 'open files' and 'max memory size', which are important to know when troubleshooting application performance issues.
