### How it works

- File with config details
- Files for each instance template
- List of utility commands for AWS EC2

### Utility

Useful to test a program on an EC2 server. For example with a maven script.

### Command list
Don't forget to prefix all the following command with ```aws-ec2-utils```

| Command | Parameters | Definition |
|---|---|---|
| config | accessKey secretAccessKey [keyPair] | Save configuration to access to Amazon Web Services and create if necessary a keypair |
| create | imageId instanceType securityGroup | Create a template file |
| start | templateId | Start an instance from a template file |
| stop | templateId | Stop an instance |
| stop all | - | Stop all instances |
| terminate | templateId | Terminate an instance |
| terminate all | - | Terminate all instances |
| list template | - | Show all template list to launch an instance |
| list stopped | - | Show all stopped instance on AWS |
| list running | - | Show all running instance on AWS |
| purge | templateId | Delete template and all running or stopped instance |
| send | templateId folder\|file | Transfer a program or a folder on the selected index |
| ssh | templateId | Launch an SSH connexion with the selected instance |
| execute | templateId folder\|file | Transfer and launch a program or all program in a directory on the selected instance |
