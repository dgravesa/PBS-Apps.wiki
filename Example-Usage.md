This example will walk through creation of a hypothetical application for performing grayscale calculation on a batch of images.

## Typical PBS script

A typical PBS script for this type of job may look like this:
```
#PBS -N grayscale_job
#PBS -A abc123
#PBS -l nodes=10
#PBS -l walltime=2:00:00
#PBS -m abe
#PBS -M my_email@ornl.gov

cd $MEMBERWORK
module load grayscale

image_list="/lustre/atlas/proj-shared/abc123/image_list.txt"
output_dir="/lustre/atlas/proj-shared/abc123/grayscale_out/"

aprun -n 160 -N 16 grayscale_batch.py -i $image_list -o $output_dir
```
The job name, input list, output directory, number of nodes, and wall time may all change for running other jobs.
**Apps** is a way to simplify the creation of these scripts using templates.
The templates are easy to write and are no more effort than writing an initial PBS script.

## Apps example

### Creating a template

To create a template PBS script, the developer only needs to replace parameters that may change with an argument.
Arguments are declared using an "!" mark and may be reused throughout the script.
Argument names use the same rules as environment variables.

```
#PBS -N !JOB_NAME
#PBS -A !ACCOUNT
#PBS -l nodes=!NUM_NODES
#PBS -l walltime=!WALL_TIME
#PBS -m abe
#PBS -M !EMAIL

cd $MEMBERWORK
module load grayscale

# !TODO remove this using VOID since it is not actually an argument

nprocs=`expr !NUM_NODES '*' 16`
aprun -n $nprocs -N 16 grayscale_batch.py -i !IMAGE_LIST -o !OUTPUT_DIR
```
*grayscale.template*

# Creating the app

To create the app, the developer needs to run `apps create`.
The developer will first be prompted to enter the app name and template script.

```
my_user@titan-ext5:~> apps create

This is the app creation utility.
Follow the prompts to create your application.

Enter app name: grayscale
Enter PBS template file: grayscale.template

Detected PBS arguments:
JOB_NAME
ACCOUNT
NUM_NODES
WALL_TIME
EMAIL
TODO
IMAGE_LIST
OUTPUT_DIR
```

Alternatively, the app name and template prompts can be avoided by running the following instead:
```
apps create grayscale -t grayscale.template
```

Next, the developer is prompted to provide default values or rules for all arguments.
Leaving the values blank makes the user input the value at job submission time.
Filling the value as "VOID" causes the argument to be discarded, such as an unused argument that has been commented out or a mistaken declaration that should not be treated as an argument.

```
For each PBS arguments, do one of the following:
- leave blank to require user input on job submission
- * specify a default value (users will still be prompted on job submission) *
- * specify a rule surrounded by `` marks (users will still be prompted on job submission) *
- type "VOID" to discard the argument

* default values or rules may contain environment variables or other arguments written as environment variables *

Enter JOB_NAME: 
Enter ACCOUNT: abc123
Enter NUM_NODES: `get-num-lines $IMAGE_LIST`
Enter WALL_TIME: `titan-get-max-walltime $NUM_NODES`
Enter EMAIL: 
Enter TODO: VOID
Enter IMAGE_LIST: 
Enter OUTPUT_DIR: $PROJWORK/$ACCOUNT/grayscale_out/$JOB_NAME

Saving application to '/ccs/proj/abc123/apps/grayscale'...
Successfully created application 'grayscale'
```

Default values may use environment variables or any other arguments treated as environment variables.
Rules may be used to compute values from shell commands.
These shell commands may also use environment variables or any other arguments treated as environment variables, such as getting the default wall time as a function of the number of nodes requested.
The scripts `get-num-lines` and `titan-get-max-walltime` are provided as commonly used utility scripts, but other commands may be used as well, including piped commands.
Anything that can return from an `echo "[rule]"` may be used.

### Submitting a job

The command to submit jobs is `apps submit [app_name]`.
The submission utility prompts users for argument values while providing defaults as an option.
The order of precedence for obtaining argument values is as follows:
1. Command line argument (will not prompt user, see below)
2. User prompt (leave blank to use default)
3. Exported environment variable
4. Default value or rule on app creation

There are multiple ways to fill argument values.
An argument may be set by exporting the argument as an environment variable before running the submission utility.
This can be convenient to use tab completion for long input paths.
Alternatively, the argument may be specified on the command line.
Arguments specified as command line options will not be given as prompts.
The command line arguments are based on the argument names themselves and are auto-generated.
A usage prompt may be accessed by running `apps submit app_name --help`

```
my_user@titan-ext5:~> apps submit grayscale --help
usage: apps submit grayscale [--wall-time WALL_TIME] [--account ACCOUNT] ...

command line arguments:

  --wall-time
  --account
  --output-dir
  --image-list
  --job-name
  --email
  --num-nodes
```

A typical workflow example of submitting a job may look like this:
```
my_user@titan-ext5:~> export IMAGE_LIST="/lustre/atlas/proj-shared/abc123/image_list.txt"
my_user@titan-ext5:~> apps submit grayscale --job-name grayscale_job
Enter EMAIL: my_email@ornl.gov
Enter IMAGE_LIST (/lustre/atlas/proj-shared/abc123/image_list.txt): 
Enter NUM_NODES (10): 
Enter WALL_TIME (2:00:00): 00:30:00
Enter ACCOUNT (abc123): 
Enter OUTPUT_DIR (/lustre/atlas/proj-shared/abc123/grayscale_out/grayscale_job): 
Writing output PBS script 'submit.pbs'...
Would you like to submit your job now? [Y/(n)] Y
```
The blank prompts are where I've accepted default values.
The submission utility creates a submittable PBS script called "submit.pbs".
This script may be run immediately or may be saved to run later.

### Submitting a job without prompt

To submit a job without prompt, users may run the submission utility with the flag ``--no-prompt`:
```
apps submit app_name --no-prompt
```
Doing so will submit the job without question, assuming all arguments are provided by exported environment variables, additional command line options, or default rules.
Submitting jobs without prompt can be useful for chaining jobs together.