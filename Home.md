Welcome to the PBS-Apps Wiki!

#### A quick note

Apps are not containers. Essentially, apps are to PBS jobs as modulefiles are to libraries. If the codes that an app is based on are moved or deleted, the app may need to be updated to reflect changes.

### Installing Apps

1. `git clone https://github.com/dgravesa/PBS-Apps.git`
2. change `APPS_ROOT` line in `apps/modulefile/apps` to install location
3. (optional) change `APPS_DIR` line in `apps/modulefile/apps` to a preferred store location
4. copy `apps/modulefile/apps` to a writable path in `$MODULEPATH`
5. if no module path is writable, add `module use /path/to/apps/modulefile` to `~/.bashrc`
6. `module load apps` to add to environment (restart shell if added to `~/.bashrc`)

### Creating an app

See an [example usage case](example-usage)

### Editing an existing app

* apps are stored in `$APPS_DIR`
* most edits can be made directly to the template PBS script
* simple edits to default rules can be made in the corresponding shell scripts
* changes to rules that add dependencies to other arguments may cause problems

### Included utility scripts

See some [included utility scripts](included-utilities)