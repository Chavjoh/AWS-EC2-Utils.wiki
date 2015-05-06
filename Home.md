### How it works

- File with config details
- Files for each instance configuration
- List of utility commands for AWS EC2

### Utility

Useful to test a program on an EC2 server. For example with a maven script.

### Command list
Don't forget to prefix all the following command with ```vm```

| Command | Parameters | Definition |
|---|---|---|
| config | accessKey secretAccessKey | Save configuration to access to Amazon Web Services and create a keypair |
| define | vmId imageId instanceType [securityGroup] | Create an instance (VM) configuration file |
| clone | newVmId vmId | Clone the VM configuration file to another |
| start | vmId | Start an instance from a template file |
| stop | vmId | Stop an instance |
| stopall | - | Stop all instances |
| kill | vmId | Terminate an instance |
| killall | - | Terminate all instances |
| list | - | Show all template list to launch an instance |
| liststate | - | Show all template list and the state of the instance |
| liststopped | - | Show all stopped instance on AWS |
| listrunning | - | Show all running instance on AWS |
| purge | vmId | Delete VM config and the corresponding running or stopped instance |
| send | vmId folder\|file | Transfer a program or a folder on the selected index |
| ssh | vmId | Launch an SSH connexion with the selected instance |
| run | vmId folder\|file | Transfer and launch a program or all program in a directory on the selected instance |
| help | - | Show help file |

## Use case
- Configuration
- Common usages with examples
- Advance usage (define, etc.)

## VM life cycle
```
VM ID --(START)--> Running -----(STOP)-----> Stopped ---(KILL)---> VM ID
Free ------------> Paying (VM + Storage) --> Paying (Storage) ---> Free
                   Expensive                 Cheaper
```

## Server side
- Create AWS Key for users
- Distribute this program with key