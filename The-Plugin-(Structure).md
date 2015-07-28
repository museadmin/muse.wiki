# Introduction

In MUSE, the plugin is the workhorse of the automation harness.

The plugin supplies a shell on the target server, not a shell script. This is an important distinction to keep in mind when learning how to use MUSE. Although the majority of plugins are implemented as shell scripts, they are also capable of running commands or tools developed in any language supported on the host.

This is a deliberate design feature. One that allows users adopting MUSE as their harness of choice, to leverage any toolsets they already have that are implemented in different languages. Adopters of MUSE should find that they do not need to refactor anything to run their existing tools, although they might want to enable verbose output for them. MUSE's automatic report parsing and summarisation thrives on verbose output, unlike human's, who find it overwhelming. So the more verbose the output, the more chance of having MUSE detect errors in tools that implement poor error trapping techniques.

The plugin can implement a single line of code, or a complex script that references external libraries of functions. Such plugins are then referenced by Suite Files for sequencing on the target servers.
 
Plugin Dependencies
* Must be executable and readable
* Muse contain a valid MUSE plugin header
* Must exist on slave and master servers
* Name must begin with m_
 

## The header
The muse plugin header is a key component of the design that contains a number of important fields, (more fields are being added in the next generation).

Because a valid header - in the correct format - is so pivotal a part of the design, shortcuts have been provided in the MUSE vim configuration to quickly and easily drop a valid header into a new plugin under development.

A plugin header can be added by entering \s in command mode in vi when in the development directory:

### The MUSE Standard Plugin Header
 
    #! /bin/bash
    ##############################################################
    ##
    ## Name                  :
    ## Author                : Bradley Atkins
    ## Description           :
    ## Date                  : 29/06/2014
    ## Args                  :
    ## Status                : Reviewed [n]
    ##                         Tested [n]
    ##                         Released [n]
    ##
    ## M_JOB_HOST
    ## M_GREP_PATTERN "^[[:alnum:]]+: |^/.*: |error|info|warning"
    ##
    ##############################################################
    SCRIPT_NAME=
 

### Plugin Header Fields

In MUSE there are critical fields in the plugin header:

* M_JOB_HOST
* M_GREP_PATTERN
* SCRIPT_NAME

**M_JOB_HOST** 
This field determines where the plugin will run. It accepts the following parameters:

Target	          E.G.	Result
Short Name        prx01o	        Runs on a single server
FQN	          prx01o.domain.com	Runs on a single server
IP Addr	          10.189.1.221	        Runs on a single server
Host Group	  PRX	                Runs on all servers with hostgroup PRX
OS	          Centos6.3	        Runs on all servers with target OS
M_RUN_HOST	  M_RUN_HOST	        Runs on server pointed to by value of 
                                        runtime variable M_RUN_HOST _(More on _
                                        _runtime variables later)_
Blank	 	Runs locally on master
 

**NOTE:** MUSE references its master database to look up the information required to resolve the run targets as detailed above. The database is loaded with host data at run time from the flat file muse.hosts. This implies that the host data is maintained by the user and is best updated by a dedicated tool / script if the user's production estate is volatile.

The master state machine waits for the connection manager to establish connections to all of the servers involved in a run prior to executing any plugins. So if the user has not updated this table and a server no longer exists, MUSE will time out and report an error.

    sqlite> .schema muse_hosts
    CREATE TABLE muse_hosts
    (
        muse_hosts_id INTEGER PRIMARY KEY,
        cluster_fqdn CHAR NOT NULL,                     -- Fully Qualified Domain name of cluster
        sname CHAR NOT NULL,                              -- Short name for server
        server_fqdn CHAR NOT NULL,                      -- Fully Qualified Server Name
        server_type CHAR NOT NULL,                      -- Hostgroup (e.g. If Puppet managed) / server type
        os CHAR NOT NULL,                                     -- Operating System
        ip CHAR NOT NULL,                                      -- IP address of server
        muse CHAR DEFAULT 'Y',                             -- If host has MUSE installed
        cluster_type CHAR DEFAULT 'QA'                 -- Cluster type - QA DEV PRODUCTION
    );
 
**M_GREP_PATTERN**
This field allows the developer to customise what constitutes an error on a per-plugin basis. So for example, if testing a mail, relay you might change the pattern to detect the word "Quarantined" as an error. 

The pattern is a regex for a case insensitive egrep run against the plugin's final report. Being able to fine tune what constitutes an error in a particular plugin with such a simple edit is a very powerful feature of MUSE. That said though, I have changed the default regex twice in the last 18 months. The regex as it stands is sufficient to catch all shell errors and anything on stdout/stderr containing the words 'error', 'info' or 'warning'. Like I said, in almost 1500 plugins, I have only had to change it twice.

MUSE has extensive and flexible mechanisms for managing false positives in plugin reports, these will be expanded on elsewhere.

**SCRIPT_NAME**
This internal variable is set to the name of the plugin you are creating and is used by the plugin itself when throwing an error via its error handling function m_fail.

E.g. 
    [[ -n ${M_RUN_TARGET_ENV} ]] || 
        m_fail 2 "Error: Target environment not set. M_RUN_TARGET_ENV expected (${SCRIPT_NAME})"

MUSE uses extensive logging when running in debug mode and also logs all errors via m_fail when running in normal mode.

**VI Shortcuts**
There are a number of repetitive activities in creating plugins and functions that would be onerous to type in by hand. To alleviate this, shortcuts have been defined in the custom vimrc file for these:
 
**VI Command Mode Shortcuts**
Shortcut	Result
    \s	        Drop in a plugin header
    \h	        Drop in a function or suite header
    \c	        Drop in a comment block
    \d	        Drop in a development document template
 

**VI Insert Mode Abbreviations**
Shortcut	Result
    $e	        Add an error trap in a function and call m_fail e.g. || m_fail 2 "Error: (${FUNCNAME})"
    $s	        Add an error trap to a plugin and call m_fail e.g. || m_fail 2 "Error: (${SCRIPT_NAME})"
    $p	        Iterate through exit codes for piped commands and call m_fail if any non zero
    $m	        Print an evidence marker to include sections of command output in summary evidence report on master
    $n	        Print an exclusion marker to exclude output from post processing of reports for errors. 
                e.g. To remove known false positives
 
**Example Plugin**
Here is an example plugin that sets the target server's environment in Foreman to that required for an upgrade. Note the explicite calls to m_fail with an error code of 2, (Fatal Error). As failing to set the host's environment correctly prior to upgrade is a fatal error, we would want MUSE to exit rather than carry on executing the next plugins in the suite. Notice also that the call to m_fail references the plugin using the SCRIPT_NAME variable.

The plugin also references several user defined run time variables, more on these in the section on variable handling and scope.
 
    #! /bin/bash
    ##############################################################
    ##
    ## Name                    :   m_set_host_environment
    ## Author                  :   Bradley Atkins
    ## Description             :   Set a host to a new environment
    ## Date                    :   24/07/2013
    ## Status                  :   Reviewed    [n]
    ##                             Tested      [n]
    ##                             Released    [n]
    ##
    ## M_JOB_HOST puppet
    ## M_GREP_PATTERN "^[[:alnum:]]+: |^/.*: |error|info|warning"
    ##
    ##############################################################
    SCRIPT_NAME=m_set_host_environment
 
    #======================================
    # Validation
    #======================================
    m_get_tmp_file ${SCRIPT_NAME} TMPFILE1
    [[ -n ${M_RUN_TARGET_ENV} ]] || m_fail 2 "Error: Target environment not set. M_RUN_TARGET_ENV expected (${SCRIPT_NAME})"
    [[ -n ${M_RUN_CURRENT_HOST} ]] || m_fail 2 "Error: Current host not set. M_RUN_CURRENT_HOST expected (${SCRIPT_NAME})"
 
    if host ${M_RUN_CURRENT_HOST} > "${TMPFILE1}"
    then
        THIS_HOST=$(head -n 1 "${TMPFILE1}" | cut -d" " -f 1)
        [[ -n ${THIS_HOST} ]] || 
            m_fail 2 "Error: Failed to resolve FQDN for host (${M_RUN_CURRENT_HOST}) (${SCRIPT_NAME})"
    else
        m_fail 2 "Error: host cmd returned ($?)(${SCRIPT_NAME})"
    fi
 
    #======================================
    # Get the environment id and update host
    #======================================
    ENV_ID=$(m_get_environment_id ${M_RUN_TARGET_ENV}) || m_fail 2 "Error: Failed to recover environment id 
for env (${M_RUN_TARGET_ENV}) (${SCRIPT_NAME})"   
    m_set_host_env ${ENV_ID} ${THIS_HOST} || 
        m_fail 2 "Error: Failed to set environment. ID = (${ENV_ID}) Environment  = (${M_RUN_TARGET_ENV}) (${SCRIPT_NAME})"
 
    echo " Success: Environment set to ${M_RUN_TARGET_ENV} for host ${M_RUN_CURRENT_HOST}"