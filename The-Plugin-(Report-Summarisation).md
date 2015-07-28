MUSE can produce many reports over a given run. I have integration test suites that regularly produce over a thousand individual reports for the plugins sequenced. This means that it can be a problem to find test evidence and errors without grepping through them all.

This is where MUSE summary reports come into their own.

By default, MUSE produces up to two reports per run:

1. Summary Errors
2. Summary Evidence

The summary errors report is only created if errors are found in the plugin reports.

The summary evidence report is only created if the developer has specifically marked output as evidence using evidence markers via the VIM abreviation $m

E.g.

    m_print_marker ${C_EVIDENCE_MARKER}

 Wrapping the output of a command between evidence markers ensures that the output is copied, as is, into the summary evidence report.

E.g.

    m_print_marker ${C_EVIDENCE_MARKER}
    ifconfig
    m_print_marker ${C_EVIDENCE_MARKER}
 

If you read the section on using exclusion markers to avoid false positives this will seem familiar. You will also recall that the ifconfig command gives a false positive for errors. So what if you want to capture the output for the summary evidence file and yet avoid triggering a false positive for an error?

    m_print_marker ${C_EXCLUSION_MARKER}
    m_print_marker ${C_EVIDENCE_MARKER}
    ifconfig
    m_print_marker ${C_EVIDENCE_MARKER}
    m_print_marker ${C_EXCLUSION_MARKER}
 

Wrapping the command in both markers as shown will ensure that the evidence is captured while the output is excluded from the post processing for errors.

Just as you can exclude false positives from the report prior to being passed, you can also do the opposite. Namely include sections of the report in the summary errors file even though they do not contain any errors. 

So if you know that a given command output is erronous even though it does not contain any recognisable error messages. E.g. No output is expected if the command succeeds, you can include the output between error markers using the VIM abbreviation $r. 

 E.g.

    m_print_marker ${C_ERROR_MARKER}
    some command
    m_print_marker ${C_ERROR_MARKER}
 

An example Plugin using Markers

Here is an example plugin I have thrown together using the markers described above:

    #! /bin/bash
    ##############################################################
    ##
    ## Name                        :   m_x
    ## Author                      :   Bradley Atkins
    ## Description              :   Test for markers
    ## Date                         :   30/12/2014
    ## Args                         :
    ## Status                      :   Reviewed    [n]
    ##                                     Tested      [n]
    ##                                     Released    [n]
    ##
    ## M_JOB_HOST
    ## M_GREP_PATTERN "^[[:alnum:]]+: |^/.*: |error|info|warning"
    ##
    ##############################################################
    SCRIPT_NAME=m_x
 
    m_print_marker ${C_EXCLUSION_MARKER}
    /sbin/ifconfig
    m_print_marker ${C_EXCLUSION_MARKER}
 
    m_print_marker ${C_EXCLUSION_MARKER}
    m_print_marker ${C_EVIDENCE_MARKER}
    /bin/netstat -n
    m_print_marker ${C_EVIDENCE_MARKER}
    m_print_marker ${C_EXCLUSION_MARKER}
 
    m_print_marker ${C_ERROR_MARKER}
    hostname
    m_print_marker ${C_ERROR_MARKER}
 

## Master Run Screen

    ====================================================================================
    Status               : Commencing MUSE run
    Start                 : Tue Dec 30 18:24:43 GMT 2014
    Master             : dev01o.mydomain.com
    User Tag          : default
    Sys  Tag          : 141230182441
    ====================================================================================
    (1)   18:24:49: - m_x                                                                                                                                               
    (dev01o)
    ====================================================================================
    Status             : Completed WITH (1) problems
    Finish Time        : Tue Dec 30 18:25:00 GMT 2014
    ====================================================================================
 

If we look at the results directory:

    [brad@dev01o .muse_dev]$ muse -flr
    =====================================================
    /var/tmp/muse/run/master/default/141230182441/m_results
    total 24
    -rw-r--r-- 1 batkins     mailcontrol 9822 Dec 30 18:24 1_dev01o.mydomain.com.2-m_x.rpt
    -rw-rw-rw- 1 mailcontrol mailcontrol 6951 Dec 30 18:24 summary.evidence
    -rw-rw-rw- 1 mailcontrol mailcontrol  389 Dec 30 18:24 summary.errors
 
    /var/tmp/muse/run/master/default/141230182441/m_results
 
We see that we have a report and two summary files: summary.evidence and summary.errors

 

## Summary Errors

    [brad@dev01o .muse_dev]$ cat /var/tmp/muse/run/master/default/141230182441/m_results/summary.errors
    ====================================================================================
     Summary of marked runtime errors in - 1_dev01o.mydomain.com.2-m_x.rpt
    ====================================================================================
                                                  @
    dev01o.mydomain.com
                                                  @
 
 Notice that the summary errors file tells us which report contains the error. Pretty obvious in this case, but when you have hundreds or thousands of reports, this is invaluable.

The summary errors file contains one error, as reported by the master, and it is the hostname. Remember that although this output isn't in itself an error, I wrapped the hostname command in error markers, so they appear in the summary report.

Notice also that the errors, (false positives) from the ifconfig command have not been mentioned in the summary errors file. This is because they have been excluded by the exclusion markers. If they hadn't been excluded, then the master would have reported 11 errors in the job and each line containing the word "errors" would be listed.

 

## Summary Evidence

Finally, I wrapped the netstat command in both exclusion markers and evidence markers. So we do not see any output from the command in the summary errors report, (probably wouldn't anyway as it contains no false positives). However if we look in the summary evidence report:

    [brad@dev01o .muse_dev]$ cat /var/tmp/muse/run/master/default/141230182441/m_results/summary.evidence
    ====================================================================================
     Summary of marked evidence in - 1_dev01o.mydomain.com.2-m_x.rpt
    ====================================================================================
                                                  .
    Active Internet connections (w/o servers)
    Proto Recv-Q Send-Q Local Address               Foreign Address             State
    tcp        0      0 10.189.1.221:22             10.189.1.251:37344          ESTABLISHED
    tcp        0      0 10.189.1.221:54578          10.189.1.221:22             TIME_WAIT
    tcp        0      0 10.189.0.221:47766          10.189.0.248:389    
    
etc.
 
    unix  2      [ ]         DGRAM                    8618
    unix  3      [ ]         DGRAM                    7214
    unix  3      [ ]         DGRAM                    7213
                                                  .
    ====================================================================================
 
 I have truncated the output, but you can see that the command output has been captured for evidence.