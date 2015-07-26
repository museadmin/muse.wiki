
## Introduction

With such a heavy emphasis on RAD it is no surprise that MUSE bristles with development tools and aids to help the developer put new plugins and suites together, even in the POC.

The number of tools and command line options has grown somewhat organically in the POC, as various ideas have been trialled to gauge their effectiveness. MUSE v1.0 uses some slightly different options, as some have been deprecated for various reasons and other options have been added for new features like manipulating the master and slave databases.

Not all of the options listed by MUSE have been implemented in both versions yet, but the majority that have proven useful have been. Rather than explain them all exhaustively here I shall just give a sample of a few of the options available as most of them will be demonstrated in use in later articles.
As so many options are available with MUSE, with more to come, a mnemonic oriented approach has been taken to naming them: 

    muse -a|--archive <tag>        :Archive tagged results
    muse -c|--clear   <tag>        :Clear all or tagged results
    muse -cat <name>               :Cat named muse file
    muse -cf|--copyf <name>        :Copy file to dev directory
    muse -cp|--copyright           :Show copyright notice
    muse -d|--delete               :Delete the current user tag. (Resets to "default")
    muse -fc|--findc [tag]         :Find [tagged] control files
    muse -fe|--finde [tag]         :Find [tagged] expected files
    muse -ff|--findf <name>        :Find muse file <name>. %<part name> for wildcard search.
    muse -fr|--findr [tag]         :Find [tagged] results
    muse -flr|--findlr [tag]       :Find last [tagged] results
    muse -ft|--findt [tag]         :Find [tagged] tmp files
    muse -gb|--get-baseline [tag]  :Get [tagged] baseline of expected results files
    muse -grep <string>            :Find occurrences of string in muse repository
    muse -h|--help
    muse -lf                       :List all muse common functions
    muse -lf [%pattern]            :List all muse common functions 'like' pattern
    muse -lp [%pattern]            :List all muse plugins 'like' pattern
    muse -lr [%pattern]            :List all results directories 'like' pattern
    muse -ls [%pattern]            :List all muse suites 'like' pattern
    muse -mdb|--mdatabase          :Login to the master database for the last run
    muse -s|--show                 :Show current results tag
    muse -sdb|--sdatabase          :Login to the slave database for the last run
    muse -t|--tag  [name]          :Set current results tag to name
    muse -vp <name>                :View content of plugin 'name'
    muse -vip <name>               :Edit plugin 'name'in vi
    muse -vs <name>                :View suite 'name'
    muse -vis <name>               :Edit suite 'name' in vi


The next generation of MUSE implements a more formal grouping of these options. The options most generally found useful when developing new plugins and suites are shown in use in the various sections below. The tools are particularly helpful when trying to find things. With 1498 plugins available at the time of writing, as well as numerous suites and libraries, it is vital to be able to access the MUSE components quickly and reliably.

##Typical Usages

### Search for a plugin %LIKE a pattern

    [brad@cdx01o .muse_dev]$ muse -lp %stop

    ===========================================================================

    Matching plugins available

    ===========================================================================

    m_project_x_inject_test_stop_to_log

    m_project_x_stop_cdx

    m_project_x_stop_cdx01o
    etc.

###Search for a Suite %LIKE Pattern

    [brad@cdx01o .muse_dev]$ muse -ls
    ===========================================================================
    Common suites available
    ===========================================================================
    ms_project_clear_all_and_load_mobile_logs
    ms_project_clear_all_and_load_protocol_logs
    etc.

###Test Tags

Show the current tag:

    [brad@cdx01o .muse_dev]$ muse -s

    Current user tag - default

Set the tag:

    brad@cdx01o .muse_dev]$ muse -t demo

    [brad@cdx01o .muse_dev]$ muse -s

    Current user tag - demo

##Run a single Plugin

Demonstrates that the user tag has been set in the header

    [brad@cdx01o .muse_dev]$ muse m_project_stop_cdx01o
    ===========================================================================
    Status: Commencing MUSE run
    Start: Sun Jun 29 16:41:00 BST 2014
    Master: cdx01o
    User Tag: demo
    Sys Tag: 140629164100
    ===========================================================================
    16:41:02: - m_project_stop_cdx01o                                  (cdx01o)
    ===========================================================================
    Status: Completed WITHOUT problems
    Finish Time: Sun Jun 29 16:41:10 BST 2014
    ===========================================================================


##Finding the Reports / Results

List all Results (-lr)

    [brad@cdx01o .muse_dev]$ muse -lr

    ==================================================

    Results found

    ==================================================

    /var/tmp/muse/run/demo/140629164100/m_results

    ==================================================

 

Find Last set of Results (-flr):

    [brad@cdx01o .muse_dev]$ muse -flr

    ==================================================

    /var/tmp/muse/run/demo/140629164100/m_results

    total 4

    -rw-rw-rw- 1 mailcontrol mailcontrol 717 Jun 29 16:41 1-m_project_stop_cdx01o.stdout

    /var/tmp/muse/run/demo/140629164100/m_results

    ==================================================

 

Show User Tag encompasses multiple runs until changed:

If we run the plugin twice, two sets of results are generated under the same demo user tag, but with a unique system tag.

    [brad@cdx01o .muse_dev]$ muse -lr

    ==================================================

    Results found

    ==================================================

    /var/tmp/muse/run/demo/140629164100/m_results

    /var/tmp/muse/run/demo/140629165111/m_results

    ==================================================

 

NOTE: System tag (140629165111) is date time stamp (YYMMDDHHMMSS) generated by MUSE

##Viewing a Report


 
    [brad@cdx01o .muse_dev]$ cat /var/tmp/muse/run/demo/140629164100/m_results/1-m_project_stop_cdx01o.stdout
    ===========================================================================

    Start                    : Sun Jun 29 16:41:02 BST 2014

    User                    : batkins

    Job                      : m_project_stop_cdx01o

    Master                 : cdx01o

    Slave                   : cdx01o

    User Tag              : demo

    Sys Tag               : 140629164100

    ===========================================================================

    Stopping store

    Stopping ods-store: [ OK ]

    ===========================================================================

    Finish: Sun Jun 29 16:41:08 BST 2014

    Duration: 0h:0m:6s

    ===========================================================================

##Catting a Plugin

Muse is happy to find and cat any file deployed:

    brad@cdx01o .muse_dev]$ muse -cat m_project_stop_cdx02o
    #! /bin/bash

    ###########################################################
    ##
    ## Name                           : m_project_stop_cdx02o
    ## Author                         : Bradley Atkins
    ## Description                    : Stop the store on a server in the
    ## integration test harness.
    ## Date                           : 09/04/2013
    ## Status                         : Reviewed [n]
    ##                                  Tested [n]
    ##                                  Released [n]
    ##
    ## M_JOB_HOST cdx02o
    ## M_GREP_PATTERN "^[[:alnum:]]+: |^/.*: |error|info|warning"
    ##
    ##############################################################
    SCRIPT_NAME=m_project_stop_cdx02o

    echo "Stopping store"

    sudo /etc/init.d/ods-store stop

    TC=0

    while ps -ef | grep storeMai[n] > /dev/null
    do
        TC=$(( TC + 1 ))

        [[ ${TC} -le 10 ]] || m_fail 2 "Error: Failed to stop store (${SCRIPT_NAME})"

        sleep 1
    done

