- [[The CDR Data Servers]]
- [[The CDR Central Server]]
- [[CDR Setup]]
- [[Starting the CDR service]]
- Stopping the CDR service
- [[GRID Proxies]]
- [[CDR Tools]]
- [[The KLOE Tape Library]] (obsolete)

To ensure that the file copy processes are handled as "atomic" activities, thus minimizing the probability of getting only part of a file copied to its destination, a **soft stop** mechanism is in place. The CDR manager can ask each instance of PadmeCDR to stop as soon as it is in a safe state by creating the `run/PadmeCDRServer_<TYPE>_<SRC>_<DST>.stop` files. E.g. `touch run/PadmeCDRServer_DAQ_DAQ_l1padme3_LNF.stop` will tell the instance which copies file from the DAQ data server l1padme3 to the LNF Tier2 disk storage to stop. Each PadmeCDR instance checks for the existence of its corresponding **stop cdr** file every time it is in a safe state: if the file is found, PadmeCDR will delete it and gracefully exit. Note that, depending on the current copy state and on the bandwidth of the network connections, several seconds or even minutes can pass before PadmeCDR reacts to the **stop cdr** file.

Of course the good old `kill` of the PadmeCDR instances still works, but this should only be used as the last resort, i.e. when the "soft stop" mechanism does not work or a gfal command gets stuck. If a PadmeCDR process is `kill`-ed, the CDR manager should verify from the log file if the last file was completely copied and manually remove any partially copied file from the destination system.

Analogously to PadmeCDR, the CDRMonitor service can be stopped with the command `touch run/CDRMonitor.stop`.
