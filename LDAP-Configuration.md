# Introduction

At the moment, the only implemented authentication option for the MUSE ssh accounts, (musemsg and museslave), is via LDAP. It will also be possible to use normal ssh keys for this purpose, but it would not be quite as secure.

# Internal User Accounts

MUSE uses two user accounts for its operation:

## museslave

The **museslave** user account is used to launch the slaves on the target servers. The ssh public key is defined in the LDAP database and contains an embedded command that only allows the key to be used to launch the slave. This is important as the slave needs to run with elevated permissions.


>    sshPublicKey: command="nohup /usr/local/bin/muse_root/slave/system/slave ${SSH_ORIGINAL_COMMAND} /dev/null 2>&1 </dev/null &",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-dss

With the **museslave** account required to run with elevated permissions, it must belong to a group with sudo permission to run anything on the target server. It is vital that we ensure that it is not possible to establish a terminal session using these credentials, or we run the risk of opening a security hole.

Embedding the command to launch the slave as a background process under **nohup**, allows us to meet this requirement. In addition to using an ssh connection to launch the slave and immediately exit the connection, the master passes various environment variables, connection information and a session ID. These are passed to the slave as the SSH variable ${SSH_ORIGINAL_COMMAND}.

See - [Single Purpose Keys](https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Authentication_Keys) for further information on this subject.

The reason that this is a secure method of operation is simple, _MUSE will only run plugins and suites that have been deployed beforehand_. Therefore, everything that MUSE does has been tested and signed off, before it makes it onto the production estate.

## musemsg

The **musemsg** account is used by both the slave and the master to implement the messaging framework. Again this uses a single purpose key:

>command="cat >> ${SSH_ORIGINAL_COMMAND}",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty

This command restricts the key in such a way that it can only be used to write to a directory on the target server. This user does not require elevated permissions. The master and slaves should create the messaging directories with write permission for this user.

NOTE: This user can write to other directories if the server has not been properly secured by the judicious application of Linux file permissions.

---

# LDAP
## sshPublicKey

In the development environment used to create MUSE, I used a file to define the users. One oddity was that the SSH Public Key had to be defined as a single line of text. Unlike the other accounts used on the system which used the more normal, block definition of the key. Presumably this is a limitation of the sshPublicKey item used in LDAP databases, when using an embedded command.

    dn: uid=musemsg,ou=people,dc=mailcontrol,dc=com
    uid: musemsg
    cn: musemsg
    objectClass: account
    objectClass: posixAccount
    objectClass: ldapPublicKey
    objectClass: top
    objectClass: shadowAccount
    loginShell: /bin/bash
    uidNumber: 1301
    homeDirectory: /home/musemsg
    host: *
    creatorsName: cn=manager,dc=bradleyatkins,dc=com
    createTimestamp: 20070502153935Z
>    **sshPublicKey: command="cat >> ${SSH_ORIGINAL_COMMAND}",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-dss AAAAB3NzaC1kc3MAAACBAOnhQfrlRAaRYs4BJvHogLdbQOF+v4BpQDoNYmveFsFG7Kf0hiyL2VLQq5X7SCedoCDEmRccsXnJ9IulZtcGLOfaJAc9MuLm63npW/ez1SlgY+LCPn+yY4rGymJI/sT00T8Ejf6W9gimMZzvzg8yNnMAkZDEC2gRiG6c87P6cJ45WdT9Eo7/2wsfsRGUwZ+q9mX3E3SO3NVQM+5FmfxXl71Ez7VgcXsh0Mh/wOXdaciaH/d**


Note that the sshPublicKey shown above is severely truncated for brevity and security. The command and key are all one line with a single space either side of **ssh-dss**.

## Groups

### musedev

The group **musedev** is required to control access to the development directory. The development directory allows users to create plugins and suites on the fly. While a highly desirable feature from the Rapid Application Development perspective, this would constitute a security loophole in Production.

### museadmin

This group has elevated permissions within the application itself.