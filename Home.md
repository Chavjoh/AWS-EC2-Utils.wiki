# How it works

- File with config details
- Files for each instance template

# Utility

Useful to test a program on an EC2 server. For example with a maven script.

# Command list

| Command | Parameters | Definition |
|---|---|---|
| aws config | accessKey secretAccessKey [keyPair] | Save configuration to access to Amazon Web Services and create if necessary a keypair |
| aws create | imageId instanceType securityGroup | Create a template file |
| aws start | templateId | Start an instance from a template file |
| aws stop | templateId | Stop an instance |
| aws stop all | - | Stop all instances |
| aws terminate | templateId | Terminate an instance |
| aws terminate all | - | Terminate all instances |
| aws list template | - | Show all template list to launch an instance |
| aws list stopped | - | Show all stopped instance on AWS |
| aws list running | - | Show all running instance on AWS |
| aws purge | templateId | Delete template and all running or stopped instance |
| aws send | templateId folder\|file | Transfer a program or a folder on the selected index |
| aws ssh | templateId | Launch an SSH connexion with the selected instance |
| aws execute | templateId folder\|file | Transfer and launch a program or all program in a directory on the selected instance |
