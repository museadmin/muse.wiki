# Introduction

**MUSE User Defined Variables** are set in files owned by the end users that are passed to **MUSE** at runtime via the command line arguments. **MUD** Variables should be constrained in scope by the developers and they should not be used to alter the logic of the suite under exectuion.

# MUSE User Defined Variables

## Use Case

A typical use case for **MUD** variables would be setting run time parameters for the suite under execution.

    1. If for example, a suite is testing an application that processes the daily business of an online trading system, **MUD** variables could be used to allow the end users the ability to set the start and end dates for the test cycle. In this fashion, the QA engineers could control if one day of business is tested, or perhaps 5 days or a month.

    2. Another example could be that Operations Engineers are using a suite to upgrade a web server in the production estate. **MUD** variables could be used to define the hostnames of the servers under upgrade.

So MUD variables are used to control the runtime parameters of the suite but should not alter the logic of the suite under execution.

Of course, although the users can define as many variables as they wish in **MUD** files and these will be exported by **MUSE** to all running slaves. They will only be used if the developers have written plugins that specifically reference them.
 
##  Ownership

* End Users
 
## Scope

* Global - Can be referenced by all plugins on all slaves.

## Type

* Sticky. Set prior to run via run file
 
# Variations

* User Defined Variables - Used to set general parameters for the suite under execution as mention in example 1 above.

* Run Hosts File - Used to parameterise slave hostnames as mentioned in example 2 above.

## User Defined Variables

### File Location

Defined in environment file user.env

[batkins@dev01o .muse_dev]$ muse -grep muse_run_environment
=====================================================
Pattern matches (muse_run_environment) in user.env
/usr/local/bin/muse_root/user/user.env
=====================================================
U_RUN_ENVIRONMENT="${HOME}/muse_user_run_environment"

Constraints

    Variable names must begin U_
    All values should be double quoted - U_VAR_NAME="Value"
    Any line containing a comment is ignored
    Filename must be passed as a runtime variable using reserved variable name "uv"
    File must be located in the user runtime directory.

Usage

muse 'ms_suite_name(-v uv="filename")'

Passing the name of the file as a runtime variable to MUSE, allows for the use of multiple run files in the user run environment  directory. So in the example below, three files could be defined with different date ranges named like so:

    day
    week
    month

Example User File

U_TEST_START_DATE="16/02/2015"

U_TEST_END_DATE="20/02/2015"

U_CURRENCY="EURO"

 
Run Host Files
 File location

Defined in environment file user.env

[batkins@dev01o .muse_dev]$ muse -grep muse_run_environment
=====================================================
Pattern matches (muse_run_environment) in user.env
/usr/local/bin/muse_root/user/user.env
=====================================================
U_RUN_ENVIRONMENT="${HOME}/muse_user_run_environment"
 
Constraints

    Can only contain variables called M_RUN_HOST.
    Values must be double quoted.
    File name is passed to MUSE using reserved runtime variable name "rh"
    File must be located in the user runtime directory.

 
Usage

Sequential sequencing:

On the command line - muse 'ms_suite_name(-v rh="file")'

or within a suite - ms_suite_name(-v rh="file")

For each line in the run host file a new instance of the suite ms_suite_name is created. MUSE compiles the user defined suites into virtual suites and uses them to sequence the execution run.

(See the section Runtime Variables for guidance on how and why all members of each suite inherit the respective values for M_RUN_HOST.)

e.g.

Run host file contains the lines:

M_RUN_HOST="server1"

M_RUN_HOST="server2"

M_RUN_HOST="server3"

 

MUSE writes the command line to a virtual suite called ms_cmd_line and recompiles the suite like so:

muse 'ms_suite_name(-v M_RUN_HOST="server1")

muse 'ms_suite_name(-v M_RUN_HOST="server2")

muse 'ms_suite_name(-v M_RUN_HOST="server3")

So if ms_suite_name was a suite that upgraded servers, it would upgrade the three servers defined in the run host file as three consecutive jobs. This is because the command line instructed MUSE to run the suite as a foreground job.

See - The Suite (Sequencing Syntax) for guidance on the usage of the reserved variable M_RUN_HOST.

 

Parallel Sequencing:

On the command line - muse 'ms_suite_name(-v rh="file") BG' or muse 'ms_suite_name(-v rh="file") BG WAIT'

or within a suite - ms_suite_name(-v rh="file") BG 

MUSE recompiles the suite as an explicit background suite like so:

muse 'ms_suite_name(-v M_RUN_HOST="server1") muse ms_suite_name(-v M_RUN_HOST="server2") muse ms_suite_name(-v M_RUN_HOST="server3") BG

or

muse 'ms_suite_name(-v M_RUN_HOST="server1") muse ms_suite_name(-v M_RUN_HOST="server2") muse ms_suite_name(-v M_RUN_HOST="server3") BG WAIT

So the suite is now run as three parallel suites, each upgrading a different server.

Again, refer to The Suite (Sequencing Syntax) if you don't understand the significance of the BG and WAIT keywords.

NOTE:

The fact that the run host file contains three entries means that the suite will always run three times, even if the suite does not make any use of the M_RUN_HOST variable.

It is the responsibility of the developer to ensure that the plugins have their M_JOB_HOST parameter set to this variable prior to delivery to the end user.

 

 NOTE:

For both run host files and user defined variable files, the reference can be embedded in amongst other runtime variables in any order.

e.g.

muse 'ms_suite_name(-v BAR="foo" -v rh="file" -v FOO="bar")

or

muse 'ms_suite_name(-v BAR="foo" -v FOO="bar" -v uv="file")

 