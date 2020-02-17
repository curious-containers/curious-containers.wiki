### RED Client cli arguments
The following arguments are only evaluated by the RED Client.

| Argument | Description |
| ------ | ------ |
| `--debug` | If this option is present, the RED Client should print verbose output about the process to stdout. |
| `--format FORMAT` | The output format of the debug information. FORMAT can be one of [`json`, `yaml`, `yml`], where `yml` is an alias for `yaml`. |
| `--non-interactive` | If present, do not ask the user interactively for variables. If a variable could not be resolved, exit with an error. |
| `--keyring-service KEYRING_SERVICE` | The keyring service to use for variable resolution. |

### Execution Engine cli arguments
The following cli arguments are forwarded to the Execution Engine. Arguments are only allowed for special execution engines. If an argument is specified, that is not valid for the selected execution engine, the RED Client should exit with an error.

[Yes]: https://raw.githubusercontent.com/iconic/open-iconic/master/png/check-2x.png
[No]: https://raw.githubusercontent.com/iconic/open-iconic/master/png/x-2x.png

| Argument | Description | Faice Support | Agency Support |
| ------ | ------ |:------:|:------:|
| `--preserve-environment ENVVAR` | The given string is interpreted as environment variable, that is forwarded to the docker container. Can be provided multiple times. | ![Yes](https://raw.githubusercontent.com/iconic/open-iconic/master/png/check-2x.png) | ![No](https://raw.githubusercontent.com/iconic/open-iconic/master/png/x-2x.png) |
| `--disable-pull` | If present, the execution engine should not pull the specified docker image. If the docker image is not present on the docker host, the execution engine should exit with an error. | ![Yes][Yes] | ![No][No] |
| `--leave-container` | If present, the execution engine should not remove the docker container after execution. | ![Yes][Yes] | ![No][No] |
| `--insecure` | If present the execution engine should allow to run docker containers with SYS_ADMIN capabilities to support FUSE-mounts | ![Yes][Yes] | ![No][No] |
| `--gpu-ids ID0,...` | The execution engine should use the GPUs identified by the given GPU-ids to execute the experiment. | ![Yes][Yes] | ![No][No] |
| `--disable-retry` | If present, the execution engine should stop the experiment execution, if the experiment failed. Otherwise the execution engine is allowed to retry the experiment. | ![No][No] | ![Yes][Yes] |
| `--disable-connector-validation` | If set, the execution engine should skip the connector validation. | ![Yes][Yes] | ![Yes][Yes] |
