# Introduction

At the moment, the only implemented authentication option for the MUSE ssh accounts, (musemsg and museslave), is via LDAP. It will also be possible to use normal ssh keys for this purpose, but it would not be quite as secure.

# Internal User Accounts

MUSE uses two user accounts for its operation:

## museslave

The **museslave** user account is used to launch the slaves on the target servers. The ssh public key is defined in the LDAP database and contains an embedded command that only allows the key to be used to launch the slave. This is important as the slave needs to run with elevated permissions.


>    sshPublicKey: command="nohup /usr/local/bin/muse_root/slave/system/slave ${SSH_ORIGINAL_COMMAND} /dev/null 2>&1 </dev/null &",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-dss

With the **museslave** account required to run with elevated permissions, it is vital that we ensure that it is not possible to establish a terminal session using these credentials, or we run the risk of opening a security hole.

See - [Single Purpose Keys](https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Authentication_Keys) for further information on this subject.

## musemsg