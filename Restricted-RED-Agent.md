This document describes the API of the restricted RED Agent (formerly Blue Agent).

## Process

The main tasks of the Restricted RED Agent are the following (see [here](https://github.com/curious-containers/curious-containers/wiki/Execution-Engine-Process#agent) for a more detailed list):
- Build the user process command
- execute input connectors
- execute user process
- execute output connectors

## Execution Environment
- The Restricted RED Agent is executed inside the docker container of the execution engine
- The current working directory of the docker container is `/cc/outputs`
- The Restricted RED Agent source code is located at `/cc/restricted_red_agent.py`
- The Restricted RED file is located at `/cc/restricted_red_file.json`

## Output files/directories
If the agent finished successfully the following files/directories are expected to be on disk:
- all files/directories, which are defined in the cli section of the user process (except they are optional).
- stdout/stderr of the user process should be saved in a file, that is named by the `cli.stdout / cli.stderr` attribute in the Restricted RED File.

## Agent stdout
The stdout of the restricted agent has to be a json formatted dictionary with the following content:

```json
{
  "command": "...",
  "process": "...",
  "debugInfo": "...",
  "inputs": "...",
  "outputs": "...",
  "state": "succeeded/failed"
}
```

#### command
The base command that is executed. This is given as list of strings.

#### process
A dictionary containing the following information:
- The `returnCode` of the user process
- The information whether the user process was executed or not
- The location of the stdout/stderr files

If the user process was executed, `returnCode` specifies the return code of the user process and `executed` is `true`. The fields `stdout` and `stderr` are filled with the paths of the files containing the stdout/stderr of the user process.

If the user process was not executed `returnCode` is `null` and `executed` is `false`. The fields `stdout` and `stderr` are `null`.

```json
{
  "returnCode": 0,
  "executed": true,
  "stdout": "/path/to/stdout.txt",
  "stderr": "/path/to/stderr.txt"
}
```

#### debugInfo
A list of strings describing the error, that happened during the agent execution. `null` if no error occurred.

#### inputs
A dictionary mapping input keys (specified in restricted RED) to metadata of the input files/directories.

```json
"inputs": {
  "myinputkey": {
    "class": "...",
    "path": "...",
    "checksum": "...",
    "size": "...",
    "listing": "..."
  }
}
```

- The `class` attribute specifies whether the given input key describes an input file ("File") or directory ("Directory").
- The `path` attribute specifies the path of the retrieved file inside the docker container.
- The `checksum` attribute specifies the SHA1 checksum of the file. This is attribute is not present for directories. The checksum has to be in the form `sha1${hex of checksum}`.
- The `size` attribute specifies the size of the file in bytes as given by the python function `os.path.getsize()`. This attribute is not present for directories.
- The `listing` attribute gives information about the subfiles/subdirectories of an directory. This attribute is not present for files.

#### outputs
A dictionary mapping output keys (specified in restricted RED) to metadata of the output files/directories. If an error occurred before the execution of the output connectors `outputs` is `null`.

```json
"outputs:" {
  "myoutputkey": {
    "class": "...",
    "glob": "...",
    "path": "...",
    "checksum": "...",
    "size": "..."
  }
}
```

- The `class` attribute specifies whether the given output key describes an output file ("File") or directory ("Directory").
- The `glob` attribute is the globing used to identify the file/directory. This is specified in the restricted RED file.
- The `path` attribute specifies the path of the file/directory inside the docker container, that was resolved from `glob`. If more than one file/directory was found it contains a list of paths. If no file/directory was found it is null.
- The `checksum` attribute specifies the SHA1 checksum of the file. This is attribute is not present for directories. The checksum has to be in the form `sha1${hex of checksum}`.
- The `size` attribute specifies the size of the file in bytes as given by the python function `os.path.getsize()`. This attribute is not present for directories.

#### state
One of "succeeded" of "failed" depending on whether the agent succeeded of failed.