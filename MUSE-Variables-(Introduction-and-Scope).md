# Introduction

The reader could be forgiven for wondering why there is a need for an introduction to MUSE variables at all. Variables are after all, ubiquitous. The good news is that we aren't going back to basics here but discussing specific implementations of MUSE variables that have been designed to control scope and ownership across a distributed cluster of servers.

The specific types of variables covered here are known as:

* Runtime Variables
* User Variables

The primary difference between these two types of variable is one of ownership. 

# Runtime Variables

Runtime variables are defined, and therefore owned, by the developers. They are used to control the logic of the deployed suites and plugins.

# User Variables

User variables are defined and owned by the end users and are used to parameterise the deployed suites and plugins.

# Why split the ownership this way?

Well consider that MUSE has been developed with deployment to production clusters in mind. Take this use case:

The Web team have produced two suites to upgrade and rollback production web proxies with their latest release:

## User Variables

These suites have been through OAT testing and have been deployed to the production CM repositories. Now the engineers in operations are going to use these suites to deploy the release, and if necessary, roll it back. It is the Operations Engineers practice to first upgrade one proxy, give it a few days to confirm it is performing well and then to maybe upgrade a few more and generally do the release in stages.

In order to provide a mechanism to allow the operations engineers to control the deployment, the suites and plugins refer to a User Variable called M_RUN_HOST to determine the host they are going to run on. So by setting the M_RUN_HOST  user variable to point to the servers they wish to ugrade or rollback, the Operations Engineers can parameterise the target servers.

Notice that this variable does not control the _logic_ of how the server is upgraded. This is the province of the Web Team who have determined — and tested — how the proxies should be upgraded. However, which servers, and when they are upgraded is an Operational consideration and should be under the control of the OPS team.

## Runtime Variables

In addition to setting the suite to use the User Variables as just described, the Web Team have also set some Runtime Variables that point to the code repositories for the upgrade and the rollback suite's to use. As the web team have tested the suite against these repo's they want to be able to enforce their usage by the operations engineers. This avoids having users mistakenly choosing the wrong repo for the deployment.

To this effect they have parameterised the suite with runtime variables that point to the repo's. These parameters are not editable by the OPS Team as they are a part of the deployed suite, (and therefore not writable) so cannot be changed without the Web Team's knowledge and cooperation.

MUSE tests the checksum of any suite or plugin it is asked to run, so even if someone manages to circumvent the read-only permissions of the suite, MUSE will throw an error and log a security warning.

 

 