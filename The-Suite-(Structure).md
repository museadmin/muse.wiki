# Introduction

While the MUSE Plugin is the workhorse that performs all tasks, the MUSE Suite is the mechanism that allows you to:

* Sequence Plugins
* Run Plugins in Background Mode
* Run Plugins in Foreground Mode
* Group Plugins into Implicit Background Groups
* Control the Scope of User Defined Variables across a Distributed Network of Servers

MUSE achieves this using a simple and intuitive syntax.

## Suite Dependencies
* Name must begin ms_
* Must be readable but is not required to be executable
* Must contain a valid header
 

## File Format

Unlike the Plugin, the Suite is not an executable file. The suite is just a container that organises the sequencing of execution and the scope of user defined variables.

Consequently the header is much simpler. 

## The Header

    [mailcontrol@dev01o .muse_dev]$ muse -cat ms_demo_hello
    ##############################################################
    ##
    ## Name        : ms_demo_hello
    ## Author      : Bradley Atkins
    ## Description : Demo a suite of plugins running 2 languages
    ## Date        : 26/07/2013
    ## Args        :
    ## Status      : Reviewed [n]
    ##               Tested   [n]
    ##               Released [n]
    ##############################################################
    m_hello_from_world_of_java
    m_hello_from_world_of_python
 

As you can see the header is purely informative and plays no part in the execution of the two plugins listed.