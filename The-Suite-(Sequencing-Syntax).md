# Introduction

MUSE implements a powerful and flexible method of sequencing the remote execution of plugins across a distributed cluster of servers.

Yet it does so using a simple and intuitive syntax that requires only a shallow learning curve.

As discussed in the earlier sections on the MUSE Plugin, it is the plugin that does the actual work. But the developer, having leveraged MUSE's RAD capabilities to quickly create plugins for a sequence of tasks they need to run, still needs to define the order they should be run in.

This is accomplished by the use of MUSE Suite files, as demonstrated in this video: 



[![You can see this in action here:](https://github.com/museadmin/muse/blob/master/wiki/muse_sequencing.png)](http://www.youtube.com/watch?v=1x5PdpjTA4c "MUSE Suite Sequencing Syntax")

## Basic Syntax (Sequencing)

### Plugins

The sequence that the MUSE Plugins are executed in is determined by their postition in the MUSE Suite. The plugins are postioned according to the following simple rules:

## Run plugins sequentially

To run two plugins in a simple sequence where each is run as a foreground job and MUSE waits for each to complete before executing the next, simply list the plugin names on consecutive lines:

### Suite File:

    m_plugin_1
    m_plugin_2

Consecutive execution is the most common form of sequencing in MUSE.

## Run Plugins as Background Group (implicit)

When multiple plugins are placed on the same line they are implicitly defined as a group. MUSE groups are executed in parallel and in the background on their target servers:

### Suite File:

    m_plugin_1 m_plugin_2
    m_plugin_3

In the example shown, **m_plugin_1** and **m_plugin_2** are executed in parallel and MUSE will not wait for them to complete before launching **m_plugin_3**. However, because it is on a line by itself, m_plugin_3 is executed as a foreground task and MUSE will wait for it to complete before moving on to any subsequent lines.

Implicit background groups are useful for launching asynchronous tasks in the background while the main suite moves on with the primary task in hand.

## Run Plugins as Implicit Background Group and Wait for Completion

The keyword WAIT is used to force MUSE to wait for an implicit background group to complete:

### Suite File:
    m_plugin_1 m_plugin_2 WAIT
    m_plugin_3

In this example, MUSE will wait for the two background plugins, running in parallel, to both complete prior to moving on to executing **m_plugin_3**. This is a much more common scenario than the previous example.

## Run Single Plugin or Suite in Background (explicit)

### Suite File:
    m_plugin_1 BG
    m_plugin_2

The single plugin, **m_plugin_1**, is executed in the background. MUSE does not wait for completion before executing next line. You can of course use the keywords **BG** and **WAIT** together in this scenario, but that would be functionally identical to running it as a foreground job.

# Summary

That is all you need to know in order to master the basic syntax of sequencing plugins within a suite.

Let's now see how this simple syntax can be used to express sequences of great complexity by embedding suites within suites...

# Suites 

Although the syntax is identical for embedding suites within suites as it is for plugins, careful consideration needs to be given to what is actually happening when you do so. 

While the syntax is unchanged and simple, the complexity of what can be expressed when you embed suites within each other is theoretically infinite and can lead to confusion.

## Sequential Suites

Running suites sequentially is identical to running plugins sequetially:

### Suite File:
    ms_suite_1
    ms_suite_2

Each suite is run sequentially as a foreground task and MUSE waits for the suite to complete before executing the next.

**NOTE:** Either of these suites can contain any number of plugins and suites within them. In the example shown, if **ms_suite_1** contained two plugins and a suite embedded within it, then all would have to complete in the correct sequence before **ms_suite_2** is executed. Such embedded suites can of course contain any number of foreground and background components as well.

So take the time to understand that these two lines might be expressing the run order for hundreds of components.

Think of them as the tip of a pyramid.

Always keep in mind that MUSE is a truely asynchronous automation framework and as such can easily take you by surprise. More on how to mitigate this later...

## Suite as part of Implicit Background Group

Suites can also be run as implicit background groups:

### Suite File:

    ms_suite_1 ms_suite_2
    m_plugin_1

**ms_suite_1** and **ms_suite_2** are both launched in the background. MUSE does not wait for completion prior to begining execution of the foreground suite **ms_suite_3**.

Of course the keywords **WAIT** and **BG** are also supported for suites. So you can instruct MUSE to wait for both suites to complete prior to execuring **m_plugin_1**, or run a single suite as a background task with the keyword **BG**.

## Example Suite 

This is a suite I use when demo'ing MUSE's ability to wrap plugins around existing tools written in other languages. A key feature of MUSE that allows adopters to leverage their own existing toolsets.

    [batkins@dev01o .muse_dev]$ muse -cat ms_demo_hello
    ##############################################################
    ##
    ## Name        : ms_demo_hello
    ## Author      : Bradley Atkins
    ## Description : Demo a suite of plugins wrapping 2 languages
    ## Date        : 26/07/2013
    ## Args        :
    ## Status      : Reviewed [n]
    ##               Tested   [n]
    ##               Released [n]
    ##############################################################
    m_hello_from_world_of_java
    m_hello_from_world_of_python
 
As you can see, this suite runs two plugins consecutively. The first is wrapping a Java Jar that echos out "Hello World" to stdout. The second wraps a Pyhon script that does the same. So the suite runs two plugins that are leveraging tools written in other languages to the native BASH that MUSE is written in.

Here is the output on the master from running it:

    ====================================================================================
    Status       : Commencing MUSE run
    Start        : Sat Jan 10 17:39:59 GMT 2015
    Master       : dev01o.30.test.blackspider.com
    User Tag     : demo
    Sys Tag      : 150110173956
    ====================================================================================
    (1) 17:40:21: - m_hello_from_world_of_java                                  (cdx01o)
    (2) 17:40:21: - m_hello_from_world_of_java                                  (cdx02o)
    (3) 17:40:21: - m_hello_from_world_of_java                                  (cdx03o)
    (4) 17:40:21: - m_hello_from_world_of_java                                  (cdx04o)
    (5) 17:40:22: - m_hello_from_world_of_java                                  (cdx05o)
    (6) 17:40:22: - m_hello_from_world_of_java                                  (cdx06o)
    (7) 17:40:44: - m_hello_from_world_of_python                                (prx01o)
    (8) 17:40:44: - m_hello_from_world_of_python                                (prx02o)
    (9) 17:40:45: - m_hello_from_world_of_python                                (prx03o)
    ====================================================================================
    Status       : Clean run. No problems reported.
    Finish Time  : Sat Jan 10 17:41:12 GMT 2015
    ====================================================================================
 

Notice that although the suite is only running two plugins, we have nine sets of results. Do you remember the section on plugin structure where I explained the role of the **M_JOB_HOST** field in the header? Well in the first plugin it was set to the Foreman Host Group CDX:

    [batkins@dev01o .muse_dev]$ muse -cat m_hello_from_world_of_java
    #! /bin/bash
    ##############################################################
    ##
    ## Name          : m_hello_from_world_of_java
    ## Author        : Bradley Atkins
    ## Description   : Demo plugin to show MUSE running JAVA
    ## Date          : 26/07/2013
    ## Args          :
    ## Status        : Reviewed [n]
    ##                 Tested   [n]
    ##                 Released [n]
    ##
    ## M_JOB_HOST CDX
    ## M_GREP_PATTERN "^[[:alnum:]]+: |^/.*: |error|info|warning"
    ##
    ##############################################################
    SCRIPT_NAME=m_hello_from_world_of_java
 
    m_find_file HelloFromjava.jar HELLO || 
        m_fail 1 "Error: Call to m_find_file failed. (${SCRIPT_NAME})"

    /usr/java/latest/bin/java -jar "${HELLO}" || 
        m_fail 1 "Error: Call to HelloFromjava.jar failed (${SCRIPT_NAME})"

As it happens there are 6 CDX servers in this cluster, so the list was expanded to accomodate them all. Similarly with the other plugin wrapping the Python script. It had its JOB_HOST set to the PRX hostgroup. So as you can see, my earlier remarks about the scope for confusion were well placed. So always check the JOB_HOST is as you expect or run MUSE with the -e option for the plugin to see how many instances it will run:

    [batkins@dev01o .muse_dev]$ muse -e m_hello_from_world_of_java
    1 - m_hello_from_world_of_java
    2 - m_hello_from_world_of_java
    3 - m_hello_from_world_of_java
    4 - m_hello_from_world_of_java
    5 - m_hello_from_world_of_java
    6 - m_hello_from_world_of_java
 
NOTE: When defining the run host as a Foreman Host Group, or explicitly assigning multiple hosts to the JOB_HOST in a plugin header. MUSE expands the list of servers into a background group for you. So the normal rule for an implicit background group applies: **All plugins are launched in parallel and MUSE does not wait for them to complete before moving on to process any subsequent lines in the suite file.**

Consequently you need to remember to add a WAIT keyword to the line in the suite if that is what is desired.

# Conclusion 

That is all you really need to know, syntax wise, to master creating your own suites of any complexity you require.

You can do a lot more with suites though to greatly extend their power, more on that in the upcoming modules on MUSE variables.