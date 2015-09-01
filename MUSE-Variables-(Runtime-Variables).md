# Introduction

Up to this point, we have introduced the reader to the **MUSE** automation harness and provided them with sufficient knowledge to implement powerful suites of plugins that can sequence tasks across a distributed cluster of servers. However, if we left it there, the **MUSE** developer would find that they needed to duplicate a lot of plugins, because there is no way to parameterise them.  

## For example:

Imagine we have six application servers (Hostgroup CDX) that are exposing a service and we want to create a suite that:

    Shuts down the service
    Upgrades the server
    Starts the service 

The command to shutdown the service is:

    /etc/init.d/our_service stop

We begin by creating a plugin to stop the service:

    ################################################################
    ## Name              : m_project_stop_service
    ## Author            : Bradley Atkins
    ## Description       : Stop the service on an cdx server
    ##                     
    ## Date              : 09/04/2013
    ## Args              :
    ## Status            : Reviewed [n]
    ##                     Tested   [n]
    ##                     Released [n]
    ##
    ## M_JOB_HOST CDX
    ## M_GREP_PATTERN "^[[:alnum:]]+: |^/.*:|error|info"
    ################################################################
    SCRIPT_NAME=m_project_stop_service

    echo "Stopping service"

    /etc/init.d/our_service stop

    TC=0
    while ps -ef | grep our_service > /dev/null
    do
        TC=$(( TC + 1 ))
        [[ ${TC} -le 10 ]] || m_fail 2 "Error: Failed to stop service (${SCRIPT_NAME})"
        sleep 1
    done

    echo "Service stopped"

So we have a plugin that works but it shuts down the service on all CDX servers within the cluster in parallel because its JOB_HOST is set to the CDX hostgroup. [See The Plugin - (Structure) ](https://github.com/museadmin/muse/wiki/The-Plugin-%28Structure%29) This is not what we want in this instance, because we want to upgrade each of our servers consecutively, thereby maintaining the service.

So how do we get MUSE to shut down just the service under upgrade?

Well we could clone the plugin and call it something like **m_project_stop_service_01** through to **_06** and then set the **JOB_HOST** to point to each one. But this would create a plethora of plugins all related to the same task. We would also need six suites to contain the plugins, one each to sequence the upgrade for each server.

What would be much better would be to parameterise the **JOB_HOST** at the appropriate time in the run.

As the sequencing of these tasks is determined by the suite, we need a mechanism to add these variables within the suite file.

## Runtime Variables

MUSE supports the defining of runtime variables within the suite file itself. For example this is a suite that performs unit testing against the variable scope mechanism:

    [batkins@dev01o .muse_dev]$ cat ms_dev_args
    ################################################################
    ## Name         : ms_arg_tests
    ## Author       : Bradley Atkins
    ## Description  : Unit tests for MUSE variable scope control
    ## Date         : 23/11/2014
    ## Args         :
    ## Status       : Reviewed [n]
    ##                Tested   [n]
    ##                Released [n]
    ##############################################################

    #======================================
    # Test special var M_RUN_HOST
    #======================================
    m_test_run_host_1(-v M_RUN_HOST="cds01o")
    m_test_run_host_2(-v rf="/opt/batkins/.muse_dev/ut/ut.run")

    #======================================
    # All children of top level suite inherit
    # all variables
    #======================================
    ms_arg_1(-v MSV1="v1" -v MSV2="v2")

    #======================================
    # Suite override is contained in scope
    #======================================
    ms_arg_2(-v MSV1="v1" -v MSV2="v2")

# Rules for Scope 

Keep in mind that when you define runtime variables in a suite, that variable is constrained in scope. 

e.g. 

If you define a variable for a plugin, then it will only be in scope for that single plugin. If you define a variable for a suite, then all members of that suite see that variable as in scope, unless overriden internally by one its members.

When defining run time variables, always quote their values.

## Embedding

Variables can be defined by embedding their definition in the component referrence like so:

    ms_arg_2(-v MSV1="v1" -v MSV2="v2")

Here, the suite called ms_arg_2 is defining two variables called **MSV1** and **MSV2** and is setting their values. These two variables are in scope for all components contained within the suite. However, this particular unit test confirms that a plugin within the suite can successfully override them.

    [batkins@dev01o .muse_dev]$ muse -cat ms_arg_2
    ################################################################
    ## Name         : ms_arg_2
    ## Author       : Bradley Atkins
    ## Description  : Test inheritance and scope of variables
    ## Date         : 17/12/2014
    ## Args         :
    ## Status       : Reviewed [n]
    ##                Tested   [n]
    ##                Released [n]
    ##############################################################

    #======================================
    # Child inherits from parent suite
    #======================================
    m_arg_1a

    #======================================
    # Child overrides parent var
    #======================================
    m_arg_2a(-v MSV1="vor1" -v MSV2="vor2")

So we can see that the plugin **m_arg_2a**  overrides the values set by the parent suite. This means that the scope for the vars is:

    **m_arg_1a** Sees the values** MSV1="v1" MSV2="v2"** (As set by parent suite in **ms_arg_tests**)
    **m_arg_2a** Sees the values **MSV1="vor1" MSV2="vor2"** (As overriden in the child suite **ms_arg_2** for the **plugin m_arg_2a**)

The plugin tests that these values are in scope like so:

    [batkins@dev01o .muse_dev]$ muse -cat m_arg_2a
    #! /bin/bash
    ################################################################
    ## Name         : m_arg_2a
    ## Author       : Bradley Atkins
    ## Description  : Confirm two vars are overrriden by plugin
    ##                suite
    ## Date         : 17/12/2014
    ## Args         :
    ## Status       : Reviewed [n]
    ##                Tested   [n]
    ##                Released [n]
    ##
    ## M_JOB_HOST
    ## M_GREP_PATTERN "^[[:alnum:]]+: |^/.*: |error|info|warning"
    ################################################################
    SCRIPT_NAME=m_arg_2a

    echo "MSV1 = ${MSV1}"
    echo "MSV2 = ${MSV2}"

    [[ ${MSV1} == "vor1" ]] || m_fail 1 "MSV1 Failed validation (${SCRIPT_NAME})"
    [[ ${MSV2} == "vor2" ]] || m_fail 1 "MSV2 Failed validation (${SCRIPT_NAME})"

 
You can see that the plugin tests that the overriden values are set for it and throws a non fatal fail if they are not. 

These values are initially parsed by the master when it is validating the command line and are recorded in the master database. If the validation succeeds, then the tables concerned are exported to the slaves and they reference them when preparing a plugin for execution.

When preparing a plugin for execution the slaves:

    Strip out all headers and comments
    Source any common libraries needed by the plugin
    Source any project level environment files in scope
    Source any project level libraries in scope
    Export any runtime variables 

When prepared for execution, the plugin looks like this:

    [batkins@dev01o .muse_dev]$ cat /var/tmp/muse/run/slave/demo/150111145026/m_exec/plugin_bin/24_m_arg_2a
    #! /bin/bash
    export M_MUSE_MAP="/var/tmp/muse/m_system/m_slave_map"
    export M_EXEC_FAILURE="/usr/local/bin/muse_root/common/bin/m_exec_failure"
    export M_LOG="/var/log/muse/slave.log"
    export PLUGIN_CTL="/var/tmp/muse/run/slave/demo/150111145026/m_exec/plugin_ctl/24_$(basename /usr/local/bin/muse_root/test/m_arg_2a).ctl"
    export MSV1="v1"
    export MSV2="v2"
    export MSV1="vor1"
    export MSV2="vor2"
    set -e
    source "/usr/local/bin/muse_root/lib/plugin.funcs"
    source "/usr/local/bin/muse_root/common/lib/print.funcs"
    source "/usr/local/bin/muse_root/lib/constants.dat"
    source "/usr/local/bin/muse_root/lib/common.funcs"
    source "/usr/local/bin/muse_root/utils/muse_mapper.funcs"
    set +e
    source "/usr/local/bin/muse_root/projects/evaluation/environment/evaluation.env"
    source "/usr/local/bin/muse_root/projects/evaluation/lib/evaluation.funcs"

    echo "running" > "${PLUGIN_CTL}"
    SCRIPT_NAME=m_arg_2a
    echo "MSV1 = ${MSV1}"
    echo "MSV2 = ${MSV2}"
    [[ ${MSV1} == "vor1" ]] || m_fail 2 "MSV1 Failed validation (${SCRIPT_NAME})"
    [[ ${MSV2} == "vor2" ]] || m_fail 1 "MSV2 Failed validation (${SCRIPT_NAME})"
    echo "finished" > "${PLUGIN_CTL}"

If you look at the export statements, you will see that first the suite level values for the variables are exported, then the overriden values. Therefore, the plugin sees the correct values and passes the test.

# Special Cases

There are three special cases to consider when declaring runtime variables:

* ** M_RUN_HOST** is a reserved variable name used for parameterising the JOB_HOST as described above.
* **rf** is also reserved for pointing to runfiles. More on them below.
* **rh** is reserved for point to a run hosts file. (See user variables section).

Usage for the first two reserved variable names is shown above in the unit test suite, **ms_arg_test**.

## M_RUN_HOST

When initially parsing the command line, **MUSE** expands each suite file and analyses where each is going to be run. If it finds that a plugin has its **JOB_HOST** set to **M_RUN_HOST** it sets that as the host in its internal database. The reason being that at this point it has not yet analysed the scope of the runtime variables. It is only after it is aware of the scope of each runtime variable that it can then update the database with the actual host.

So for this reason, **M_RUN_HOST** is reserved as a special name.

Keep in mind that **M_RUN_HOST**, when defined at suite level, is in scope for all of its members.

## rf (Run files)

A runtime variable called **rf** is expected to point to a runfile. Runfiles are used when you have so many runtime variables that it would be clumsy to embed them all in the object's declaration, (although you could do so if you wished).

Runfiles contain declarations in this form:

    VariableName="Value"

One entry per line. 

In this way you can add hundreds of variables if needed and they will be restrained in scope in the same way as described above.

### NOTE:

There is a potential for a security loophole here. If you set the runfile variable to point to a file outside of MUSE's repository, e.g. **/tmp** or the user's home directory then you are allowing the users to define the value of the enclosed variables. Effectively turning them into a hybrid variable type that is part runtime and part user variable. 

This is not good practice and should be unnecessary. See **MUSE Variables (Introduction and Scope)** for a discussion on user variables.

 
 