### How it works

- File with config details
- Files for each instance template
- List of utility commands for AWS EC2

### Utility

Useful to test a program on an EC2 server. For example with a maven script.

### Command list
Don't forget to prefix all the following command with ```vm```

| Command | Parameters | Definition |
|---|---|---|
| config | accessKey secretAccessKey [keyPair] | Save configuration to access to Amazon Web Services and create if necessary a keypair |
| define | vmId imageId instanceType securityGroup | Create an instance configuration file |
| clone | newVmId vmId | Clone the instance configuration file |
| start | vmId | Start an instance from a template file |
| stop | vmId | Stop an instance |
| stopall | - | Stop all instances |
| kill | vmId | Terminate an instance |
| killall | - | Terminate all instances |
| listid | - | Show all template list to launch an instance |
| liststopped | - | Show all stopped instance on AWS |
| listrunning | - | Show all running instance on AWS |
| purge | vmId | Delete template and all running or stopped instance |
| send | vmId folder\|file | Transfer a program or a folder on the selected index |
| ssh | vmId | Launch an SSH connexion with the selected instance |
| run | vmId folder\|file | Transfer and launch a program or all program in a directory on the selected instance |
