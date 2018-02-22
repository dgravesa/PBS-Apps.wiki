### get-num-lines

```
usage: get-num-lines file_name
```
Takes an input file name and returns the number of lines. May be useful to determine the number of nodes to use based on the size of a list of inputs. Equivalent to `wc -l $file_name | cut -f 1 -d ' '`.

### mkdir-test-writable

```
usage: mkdir-test-writable dir_name
```
Takes a directory name and attempts to create the directory if it does not exist. Then, returns exit code 0 (success) if directory is writable or non-zero code (failure) if directory is not writable. May be useful as an initial check of an output directory before starting the compute portion of a job.

### titan-get-max-walltime

```
usage: titan-get-max-walltime num_nodes
```
Takes the number of nodes requested and returns the maximum allowed wall time as a string of the form HH:MM:SS. May be useful as a default rule for wall time.