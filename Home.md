### How it works

- A file is used to store AWS credentials
- Each template details is stored in a file in a specific folder
- An API to manage AWS services and specific business for this tool are available
- A list of utility commands are available for an easy use like described below

### Command list
Don't forget to prefix all the following command with ```vm``` to call the wrapper.

| Command | Parameters | Definition |
|---|---|---|
| config | accessKey secretAccessKey | Save configuration to access to Amazon Web Services and create a KeyPair |
| define | vmId imageId instanceType [securityGroup] | Define a template file to manage a virtual machine (VM). Create if necessary the security group |
| clone | newVmId vmId | Clone a VM Template file |
| start | vmId | Start a VM |
| reboot | vmId | Reboot a VM
| stop | vmId | Stop a VM |
| stopall | - | Stop all VMs |
| kill | vmId | Terminate a VM |
| killall | - | Terminate all VMs |
| list | - | Show list of all VM templates |
| liststate | - | Show list of all VM templates with state for each |
| listdetails | - | Show list of all VM templates with all details for each |
| liststopped | - | Show list of all VM templates with stopped state |
| listrunning | - | Show list of all VM templates with running state |
| purge | vmId | Delete VM template and terminate the corresponding instance on Amazon |
| send | vmId folder\|file [username] | Transfer a file or a folder on the selected instance |
| ssh | vmId [username] | Launch a SSH connexion with the selected instance |
| run | vmId folder\|file [username] | Transfer and launch a program or all program in a directory on the selected instance. To be executed files must have SH or RUN extension |
| help | - | Show list of all commands |

## Server side
You must have done the following steps on the server side :
- Create a user and get the Access Key and Secret Access Key needed to configure this tool.

## Use case
- Configuration
	- Configure your access with ``vm config yourAccessKey yourSecretAccessKey``
	- Create a new VM template for an Ubuntu 14.04LTS with ``vm define ubuntu14.04 ami-d05e75b8 t2.micro``

- Common usages with examples
	- Start the instance with ``vm start ubuntu14.04``
	- Open an SSH terminal with ``vm ssh ubuntu14.04 ubuntu``
	- Run a shell file on the VM with ``vm run ubuntu14.04 myShell.sh ubuntu``
	- Stop the VM with ``vm stop ubuntu14.04``
	- Terminate the VM with ``vm kill ubuntu14.04``

## Virtual machine image (AMI)
You can find some AMI list on:
* [AWS Marketplace](https://aws.amazon.com/marketplace)
* [Ubuntu](http://cloud-images.ubuntu.com/locator/ec2/)
* [Amazon Linux](https://aws.amazon.com/fr/amazon-linux-ami/)
* [CentOS](https://wiki.centos.org/Cloud/AWS)
* [Debian Jessie](https://wiki.debian.org/Cloud/AmazonEC2Image/Jessie)

## Virtual machine life cycle
```
VM Template -(START)-> Running -----(STOP)-----> Stopped ---(KILL)---> VM Template
Free ----------------> Paying (VM + Storage) --> Paying (Storage) ---> Free
                       Expensive                 Cheaper
```