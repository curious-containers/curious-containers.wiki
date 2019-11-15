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