## RED Client Process
- Validation of RED File (including unused sections)
- Template key resolution

## Execution Engine
- Validate RED file without templates
- Split batches
- Preprocessing as defined in CWL Standard (See [here](https://www.commonwl.org/v1.0/CommandLineTool.html#CommandInputRecordSchema)) (to be implemented)
- Generate `path`, `nameroot`, `nameext`
- Resolve input references
- Copy blue agent, blue file, outputs/inputs directory into container
- *execute blue agent*


## Blue Agent Process
- Build command from inputs
- Protected key resolution (remove underscores)
- Check cli-version of all connectors
- Run validate functions of all connectors
- Receive/Mount Connectors
- Check inputs
- Execute command
- Check outputs
- Send outputs
- Unmount directories