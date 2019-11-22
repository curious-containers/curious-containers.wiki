This section describes the restricted RED format for Release `8.2`.

## Description
Restricted RED is the result of the execution engine process and the restricted RED Agent can execute an restricted RED file. Restricted RED is similar to the original RED Format, but has several limitations and requirements:
- every restricted RED data describes only one batch
- there are no input references to resolve
- there are no variable keys to resolve
- the base command is always a list of strings (possibly a list with only one argument)
- the attributes of input files/directories are complete (attributes are: [path, basename, dirname, nameroot, nameext])
- the keys `cli.stdout` and `cli.stderr` are always set to some string (defined by the user or the execution engine)
- there is no `redVersion` in the data
- there is neither a `container` nor an `execution` description in the data

## Format
The top level format looks like the following:
```yaml
{
  command: ...
  cli: {
    inputs: ...
    outputs: ...
    stdout: ...
    stderr: ...
  }
  inputs: ...
  outputs: ...
}
```

#### command
`command` has to be a list of strings. This only describes the base command. Further cli arguments, which are added by evaluating inputs are not contained in this list.

#### cli inputs
`cli.inputs` describe the cli of the command to execute. They are a copy of the RED `cli.inputs`.

#### cli outputs
`cli.outputs` describe the output files/directories, that are created by the user command. They are a copy of the RED `cli.outputs`, except that input references are resolved.

#### cli stdout/cli stderr 
`cli.stdout`/`cli.stderr` defines a filename where the restricted RED agent has to create a file that contains stdout/stderr of the user process. These fields are required even, if the original RED data did not contain them. Thereby the execution engine knows where the stdout/stderr file is located inside the docker container.

#### inputs
`inputs` describe the input data that is used for this experiment. `inputs` contains a dictionary with keys matching the keys of `cli.inputs`. The values of these keys contains for a `string`, `number` or `boolean` value for primitive types or a dictionary containing access information for files/directories.

In difference to the RED format there are some keys, that must be present for every file/directory (that is not optional and omitted).
Required keys for input files: path, basename, dirname, nameroot, nameext
Required keys for input directories: path, basename

#### outputs
`outputs` describe how to handle files/directories, that are created by the user process (stdout/stderr are treated as files in this regard). Contains a dictionary containing access information how to send the files/directories. This is a copy of the RED outputs section