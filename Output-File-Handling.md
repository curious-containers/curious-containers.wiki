This text describes under which conditions which output files/directories are written (for cc-agency and cc-faice).

There are several conditions which can be given:
- **process failed:** The process called by the agent did fail (otherwise it succeeded)
- **associated connector:** This is True, if there is a connector specified for this file/directory
- **no connectors:** True, if not a single connector is specified. False, if at least one connector is specified in the red data
- **stdout name specified:** True, if the red data contains the `cli.stdout` key (same for `stderr`)

## Faice
There are two ways to transfer files/directories to the user in cc-faice:
- **outputs-directory:** Files/Directories are copied into an `outputs`-directory after the agent exited.
- **connectors:** Files/Directories are send by connectors specified in the outputs section of the red file.

### If the executed process succeeds:
- If a *file/directory*, has an *associated connector*, it is transferred by their connector
- All *files/directories* are copied into the *outputs directory*, if cli outputs are specified, but *no connector* at all is specified (stdout/stderr are included)

- if there is a connector associated with `stdout` this connector is used to transfer the stdout file (same for stderr)
- if there is a name specified for stdout, stdout is copied to the output-directory (same for stderr)

### If the executed process fails:
- no *files/directories* are transferred into the *outputs-directory* (except stdout/stderr)
- no *files/directories* are send by connectors

- stdout/stderr is *not* send by connector
- stdout/stderr are both copied into the *outputs-directory*. They are named after the user specification in the RED file. If the user has not provided a name for stdout/stderr they are named `stdout.txt` respectively `stderr.txt`.
  - If the agent failed before the user process was executed, stdout/stderr are not created. This is possible, if an input connector fails.


## Agency
There are two ways to transfer files/directories to the user of the agency:
- **GridFS:** Files are copied into the MongoDB GridFS storage of the agency after the agent exited.
- **connectors:** Files/Directories are send by connectors specified in the outputs section of the red file.

### If the executed process succeeds:
- if a *file/directory* has an associated connector, the file is send by this connector
- if there is a name specified for stdout/stderr, a file with the content of stdout/stderr is created in the GridFS storage of the DB.

### If the executed process fails:
- no *files/directories* are transferred into the *mongodb GridFS* (stdout/stderr excluded)
- no *files/directories* are send by connectors

- stdout/stderr is *not* send by connector
- stdout/stderr are both copied into the *mongodb GridFS*