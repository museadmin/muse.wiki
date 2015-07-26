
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

