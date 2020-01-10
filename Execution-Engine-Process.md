The following list describes the steps to execute a red experiment. This process is divided into 3 Parts.

The first part "RED Client Process" can be implemented as a program that is compatible with different execution engines (step 2). The execution engine to use is defined in the `execution` field inside the red file. The way of transmitting the red data can vary, depending on the implementation of the execution engine. The result of this part is a red data object without template keys that is committed to an execution engine.

The second part "Execution Engine" transforms the given red data by splitting this data in (possibly multiple) batches and processing these batches. Further this component manages to create a docker container for each batch and start the agent inside this container. Afterwards the results of the agent execution are investigated.

The third part is the execution of the agent as part of the execution engine. This program runs inside the docker container.

## RED Client
- Validation of RED File (including unused sections)
- Template key resolution
- **Commit to Execution Engine**

## Execution Engine
- Validate RED data (prohibit templates)
- Convert Red to Restricted Red:
  - Split batches
  - Preprocessing as defined in CWL Standard (See [here](https://www.commonwl.org/v1.0/CommandLineTool.html#CommandInputRecordSchema)) (to be implemented)
  - Normalize `baseCommand` by converting it to `list[str]`
    - If the RED data does not specify a `baseCommand` convert it to an empty list 
  - Generate `path`, `nameroot`, `nameext`
  - Resolve input references
- Create/start docker container
  - Consider FUSE-mounts
- Copy blue agent, blue file, outputs/inputs directory into container
- **run Agent**
- investigate agent results


## Agent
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