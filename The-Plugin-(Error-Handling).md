# MUSE Explicit Error Handling

There are quite a few options for error handling in MUSE plugins that provide a flexible and comprehensive solution.

The plugin can explicitely test for errors and throw a fail via its error handling function m_fail.

E.g. Explicitly test the exit code of a command:

    slurp 10 || m_fail 2 "Call to sleep command failed with exit code ($0) (${SCRIPT_NAME})"

So the misspelled sleep command is explicitly caught by the error trap, (best practice) and the error handler m_fail is called with an error level of fatal (2). Because explicitly testing the result of every command is best practice, a VI shortcut has been provided to implement this with the minimum of typing. 

When in the development directory, if you edit a plugin, you can use the abreviation $s to tack the error test onto the end of any command. The abreviation expands to:

    || m_fail 2 "Error: (${SCRIPT_NAME})"

So you just have to enter your error message between the "Error:" and (${SCRIPT_NAME}) and set the fail level to 1 if this is a non fatal error.

Similarly, if error trapping in a function in a common library, (more on libraries later) you can use the abreviation $e 

    || m_fail 2 "Error: (${FUNCNAME})"

This will give you the same call mechanism but will reference the name of the function rather than the plugin when throwing the fail.

#The M_FAIL Function

    ##############################################################
    ##
    ## Name                              :   m_fail
    ## Author                             :   Bradley Atkins
    ## Description                     :   Handle a failure for a plugin. Set an
    ##                                            action for slave state machine and exit
    ## Date                                :   22/06/2014
    ## Args                                :   1 - Fail level
    ##                                            2 - Failure msg
    ## Status                             :   Reviewed    [n]
    ##                                            Tested         [n]
    ##                                            Released     [n]
    ##############################################################
    m_fail()
    {
        #======================================
        # If called with wrong args then exit
        #======================================
        [[ $# -eq 2 ]] || exec "${M_EXEC_FAILURE}"
 
        #======================================
        # Write the error to the log
        #======================================
        m_log_msg "${2}" "ERROR"
 
        #======================================
        # Echo to stdout so appears in report
        #======================================
        echo "${2} Error Level (${1})"
 
        #======================================
        # Test the error level
        #======================================
        case ${1} in
            1)
               #======================================
               # Not a fatal error
               #======================================
               echo "HANDLE_NON_FATAL_ERROR|${2}" > "${PLUGIN_CTL}"
               exec "${M_EXEC_FAILURE}"
               ;;
            *)
               #======================================
               # Fatal error.
               #======================================
               echo "HANDLE_FATAL_ERROR|${2}" > "${PLUGIN_CTL}"
               exec "${M_EXEC_FAILURE}"
               ;;
        esac
 
    }
 
The m_fail function for the plugins is found in the common library **plugin.funcs**. This function logs the error and then writes an action to its control file and forces the plugin to exit.
 
After this the Slave State Machine periodically sweeps for plugins that have exited. When a completed plugin is found, it logs the fact in the slave database and informs the master that the plugin has completed.
 
It then looks to see if either of its error handling actions are referenced within the plugin's control file.
 
e.g. **HANDLE_FATAL_ERROR** or **HANDLE_NON_FATAL_ERROR**.
 
If either action is referenced it sets the payload for the action to the error message and sets the appropriate error handling action.
 
Error Trap in CHECK_FOR_COMPLETED_JOBS

 E.g. Within the Slave's action CHECK_FOR_COMPLETED_JOBS we have this code:

    #======================================
    # Check for reported errors in plugin
    #======================================
    SM_PLUGIN_CTL="${M_PLUGIN_CTL}/${SM_MASTER_EXEC_ID}_${SM_JOB_NAME}.ctl"
    
    if grep "HANDLE_FATAL_ERROR" "${SM_PLUGIN_CTL}"
    then
        m_log_msg "Fatal Error reported by plugin (${SM_JOB_NAME})" "ERROR"
        m_set_action_payload "$(cat ${SM_PLUGIN_CTL} | cut -d"|" -f 2)" "HANDLE_FATAL_ERROR"
        m_write_action "ACT" "HANDLE_FATAL_ERROR"
    elif grep "HANDLE_NON_FATAL_ERROR" "${SM_PLUGIN_CTL}"
    then
        m_log_msg "Non fatal Error reported by plugin (${SM_JOB_NAME})" "ERROR"
        m_set_action_payload "$(cat ${SM_PLUGIN_CTL} | cut -d"|" -f 2)" "HANDLE_NON_FATAL_ERROR"
        m_write_action "ACT" "HANDLE_NON_FATAL_ERROR"
     fi
 

## Fatal Error Action in Slave

If we take a look at one of the actions:

    #======================================
    # Fatal Error in plugin
    #======================================
    if m_read_action "HANDLE_FATAL_ERROR"
    then
        m_get_payload_from_state_machine "HANDLE_FATAL_ERROR" SM_MSG
        #======================================
        # Attempt to tell the master about it
        #======================================
        m_log_msg "PLUGIN - Informing Master of Fatal Error (${SM_MSG})" "ERROR"
        m_get_epoch_milliseconds SM_TM
        m_new_outbound_msg "0" "${SM_TM}" "${SM_MSG_THREAD_ID}" "1" "$(hostname)" /
                "    ${SM_MSG_SENDER}" "HANDLE_FATAL_ERROR" "$(hostname),${SM_MSG}" /
                           "OUTBOUND" "NEW" "${M_SESSION_ID}" SM_MID
        m_inc_thread_id
 
        ## Set a timer to check for ack
        m_set_timer $(( SM_TM + (M_ACK_TO * 1000))) "${SM_MID}" "CHECK_ACK_RECEIVED" "ACT"
 
        m_write_action "SKIP" "HANDLE_FATAL_ERROR"
        m_write_state "TRUE" "ERRORS_OCCURRED"
    fi
 

Notice that having sent the error message to the master the action simply disables itself, (m_write_action "SKIP") rather than exiting the state machine. 

This is because the master, upon hearing that a fatal error has occurred somewhere on the cluster, tells all slaves to shutdown. So the slave needs to keep running until it receives the shutdown message from the master. Because if the master doesn't receive an ACK for the shutdown message, it will report that the slave didn't shut down in a timely fashion. 

At present, the master simply waits for an ack from all slaves acknowledging receipt of the shutdown message before reporting that MUSE has shut down due to an error. This probably isn't sophisticated enough. If a slave needs to shutdown a plugin gracefully that is involved in some kind of intensive or stateful process, then it might not actually shutdown within the timeout.  

It would probably be better to have the slave report it is shutting down via an explicit message to that effect and allow for this scenario.


# MUSE Default Error Handling

So what if an error occurs that we don't explicitly test for? 

Unhandled errors are usually caught by the master when post processing the report from a plugin. Reports are written back to the master by the slave when each plugin completes execution. As these reports arrive, the master state machine picks them up and post processes them for errors. To do this it uses the pattern M_GREP_PATTERN from the plugin header:

E.g. 

M_GREP_PATTERN "^[[:alnum:]]+: |error|info|warning"

This is a regex for a case insensitive egrep of the report that picks up things like shell errors and any lines containing the words "error", "info" or "warning". If a match is found for any of these strings then an error is recorded in the summary error report.

By including this pattern in the header of each plugin, rather than in the post processing function, we can tune the error trapping on a per-plugin basis. This is particularly useful when using MUSE to run test harnesses.

For example, if you have a plugin testing a mail relay, you might want to consider the word "delivered" to be a failure if it appeared in the plugin report, because your test message contained a virus signature that you were supposed to detect and quarantine. 

When an error is detected in this fashion, the master colours the line listing the plugin with the default error colour in real time.

## False Positives

So what if we want to handle output that will trigger false positives using the default regex? Well there are a number of options:

Change the regex. (e.g. If we know that a command will produce output that contains an information line that is not an error, we can delete the "info" pattern.
Exclude the output from the post processing. (See Exclusion Markers below)
Process the output in the plugin. (Write cmd output to a tmp file and explicitly process it for errors and success). 
 Change the regex

Remember, this is just a pattern for a case insensitive egrep. You can add or subtract from it as you see fit. Note that it is unlikely you will ever need to delete it entirely, see Exclusion Markers.

If you do change it though, be sure to test that it behaves as you expect.

## Exclusion Markers

Exclusion markers are available to exclude any output from post processing and can be added via the VI abreviation $n

    m_print_marker ${C_EXCLUSION_MARKER}
    ifconfig
    m_print_marker ${C_EXCLUSION_MARKER}
 

The ifconfig command contains lines of output that have false positives for errors:

    RX packets:1739425349 errors:0 dropped:113 overruns:0 frame:0
    TX packets:1349779286 errors:0 dropped:0 overruns:0 carrier:0
 

So if we wanted to have our plugin record the output of the command without triggering a false positive then we can put it between exclusion markers as shown. This will prevent the master from processing the command output whille allowing it to process the rest of the report.

You can have multiple examples of exclusion markers but be sure to ensure they are used in matching pairs or you might miss errors you want to trap.

Naively excluding output from processing as shown above has limitations. Namely that genuine errors might be reported in the excluded output and they will be missed. 

## Handling the Error Locally in the Plugin

More useful is to redirect the excluded output into a temporary file and process it yourself within the plugin. you can then explicitely call m_fail if your code detects a failure.  

E.g.

    m_get_tmp_file ${SCRIPT_NAME} TMPFILE
 
    m_print_marker ${C_EXCLUSION_MARKER}
    Some command > "${TMPFILE}"
    m_print_marker ${C_EXCLUSION_MARKER}
 
    while read LINE
    do
        Test for errors here and call m_fail if found
    done < "${TMPFILE}"
 

When using a temporary file, always get it by calling m_get_tmp_file. by providing it with a unique name and a variable you want to assign the path to, you will get a unique file within the m_tmp directory for the results of the run. 