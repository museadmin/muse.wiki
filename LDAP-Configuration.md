# Introduction

At the moment, the only implemented authentication option for the MUSE ssh accounts, (musemsg and museslave), is via LDAP. It will also be possible to use normal ssh keys for this purpose, but it would not be quite as secure.

# Internal User Accounts

MUSE uses two user accounts for its operation:

## museslave

The **museslave** user account is used to launch the slaves on the target servers. The ssh public key is defined in the LDAP database and contains an embedded command that only allows the key to be used to launch the slave. This is important as the slave needs to run with elevated permissions.


>    sshPublicKey: command="nohup /usr/local/bin/muse_root/slave/system/slave ${SSH_ORIGINAL_COMMAND} /dev/null 2>&1 </dev/null &",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-dss

With the **museslave** account required to run with elevated permissions, it is vital that we ensure that it is not possible to establish a terminal session using these credentials, or we run the risk of opening a security hole.

Embedding the command to launch the slave as a background process under **nohup**, allows us to meet this requirement. In addition to using an ssh connection to launch the slave and immediately exit the connection, the master passes various environment variables, connection information and a session ID. These are passed to the slave as the SSH variable ${SSH_ORIGINAL_COMMAND}.

See - [Single Purpose Keys](https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Authentication_Keys) for further information on this subject.

## musemsg

The **musemsg** account is used by both the slave and the master to implement the messaging framework. Again this uses a single purpose key:

>command="cat >> ${SSH_ORIGINAL_COMMAND}",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty

This command restricts the key in such a way that it can only be used to write to a directory on the target server. This user does not require elevated permissions. The master and slaves should create the messaging directories with write permission for this user.

NOTE: This user can write to other directories if the server has not been properly secured by the judicious application of Linux file permissions.

# LDAP

In the development environment used to create MUSE, I used a file to define the users. One oddity was that the SSH Public Key had to be defined as a single line of text. Unlike the other accounts used on the system which used the more normal, block definition of the key:

## Normal Key Definition Layout for LDAP sshPublicKey Item 
>    createTimestamp: 20070502153936Z
>    sshPublicKey: ssh-dss AAAAB3NzaC1kc3MAAACAX9dvq71+4mUE9bp9xV3J0BSowJiGWKX/4RFX
 zjQ73W36vxvKBz1A9In59NiQyH4ocXkf+Gx51A2kKhe2Fw8JYY/QfiCjVVhFf6S0+FDSbAF5AwrRz
 dQ8Vd0IC4r3AyYl2syJEr840n0X4WzCrZfdCgMHt7NEjyZBebotnOP7AsUAAAAVAID736/ivUc/lW
>                                     -*-
>     IoFdIpwYXB2GVy1QX5/bKwKXxGUchvrjlFeoXKDZRt00h6eWy35Khw9piyDNByml7pWyNX190k8LD
 jRKyf0uCBZXS/Fe6zdy+JtBZG86vr7nJ4BJq+VJSw1t4k1x1J+h3/DpvHC dsa-key-20070508

## Layout for Single Purpose Key Must be Single Line
>    sshPublicKey: command="cat >> ${SSH_ORIGINAL_COMMAND}",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-dss AAAAB3NzaC1kc3MAAACBAOnhQfrlRAaRYs4BJvHogLdbQOF+v4BpQDoNYmveFsFG7Kf0hiyL2VLQq5X7SCedoCDEmRccsXnJ9IulZtcGLOf1RJEyn8oYjlghAT4es+m3DZHYNxXSBg9bp2Mmvi1Jge6OakEFJXCFWIRbmOFylt6QDNOlvgnws4EqLf7lKOHjAAAAFQCQGPePxm3Uai0DRBnJ5VeBbmQCGwAAAIEAx3JmlvE **etc.**