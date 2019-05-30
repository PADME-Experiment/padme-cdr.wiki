- [[The CDR Data Servers]]
- [[The CDR Central Server]]
- [[CDR Setup]]
- [[Starting the CDR service]]
- [[Stopping the CDR service]]
- [[GRID Proxies]]
- CDR Tools

The CDR packages includes several tools to execute stand-alone tasks.

- [VerifyRunsToRemove](#VerifyRunsToRemove) - Compare content of DAQ data servers with files stored at CNAF
- [VerifyRun](#VerifyRun) - Compare data from a single run between two sites
- [TransferRun](#TransferRun) - Copy a run from one site to another using parallel streams

***

### VerifyRunsToRemove
VerifyRunsToRemove compares the current content of the DAQ data servers (l1padme3 and l1padme4) with the files already stored on the CNAF Tape Library and reports a list of run directories which can be safely removed from the data servers.

The tool syntax is:
```
[leonardi@padmeui cdr]$ ./VerifyRunsToRemove -h
Usage: ./VerifyRunsToRemove [-D dst_site] [-y year] [-h]
Default: compare content of year 2019 on DAQ servers with CNAF
```
If no arguments are given, the script will get a full list of the rawdata files on the data servers and print a line for each run directory specifying if all the files in that directory are also present at CNAF or if there are differences: in this last case the run must NOT be deleted on the DAQ data servers.
```
[leonardi@padmeui cdr]$ ./VerifyRunsToRemove
=== Run run_0000000_20190219_094513 matches between DAQ(l1padme3) and CNAF ===
=== Run run_0000000_20190219_111647 matches between DAQ(l1padme3) and CNAF ===
=== Run run_0000000_20190219_155018 matches between DAQ(l1padme3) and CNAF ===
=== Run run_0000000_20190219_201526 matches between DAQ(l1padme3) and CNAF ===
...etc...etc...
```
Please note that, to improve performance, files are just checked for existance in the CNAF Tape Library. The `-c` option enables the much safer but much much slower adler32 checksum verification of the compared files. If you feel paranoid and there is plenty of time before the data servers fill up, you can enable this feature. However note that an adler32 checksum verification is active during each step of the PadmeCDR file copying process, so in principle this check is redundant.

***

### VerifyRun
VerifyRun checks if all the files of a given run matches between two sites. 

The tool syntax is:
```
[leonardi@padmeui cdr]$ ./VerifyRun -h
VerifyRun -R run_name [-S src_site] [-D dst_site] [-s daq_server] [-Y year] [-c] [-v] [-h]
  -R run_name     Name of run to verify
  -S src_site     Source site. Default: CNAF. Available ['LNF', 'LNF2', 'CNAF', 'KLOE', 'DAQ']
  -D dst_site     Destination site. Default: LNF. Available ['LNF', 'LNF2', 'CNAF', 'KLOE', 'DAQ']
  -s daq_server   Name of data server if src_site or dst_site is DAQ. Available ['l1padme3', 'l1padme4']
  -Y year         Specify year of data taking. Default: year from run name
  -c              Enable checksum verification (very time consuming!)
  -v              Enable verbose mode (repeat to increase level)
  -h              Show this help message and exit
```
The -v option can be repeated multiple times to activate more detailed reports:
```
[leonardi@padmeui cdr]$ ./VerifyRun -R run_0000000_20190208_163140
=== Run run_0000000_20190208_163140 matches between CNAF and LNF ===
[leonardi@padmeui cdr]$ ./VerifyRun -R run_0000000_20190208_163140 -v

=== VerifyRun run_0000000_20190208_163140 between CNAF and LNF ===
2019-04-30 08:54:55 - at CNAF          run run_0000000_20190208_163140 contains 2270 files
2019-04-30 08:54:57 - at LNF           run run_0000000_20190208_163140 contains 2270 files
=== Run run_0000000_20190208_163140 matches between CNAF and LNF ===
[leonardi@padmeui cdr]$ ./VerifyRun -R run_0000000_20190208_163140 -v -v

=== VerifyRun run_0000000_20190208_163140 between CNAF and LNF ===
2019-04-30 08:55:24 - at CNAF          run run_0000000_20190208_163140 contains 2270 files
2019-04-30 08:55:25 - at LNF           run run_0000000_20190208_163140 contains 2270 files
2019-04-30 08:55:25 - Starting verification of run run_0000000_20190208_163140 (2270 files) between CNAF and LNF
run_0000000_20190208_163140_lvl1_00_000.root - OK - size  976438547
run_0000000_20190208_163140_lvl1_00_001.root - OK - size  976438517
... 2270 files listed ...
run_0000000_20190208_163140_lvl1_04_452.root - OK - size  906011225
run_0000000_20190208_163140_lvl1_04_453.root - OK - size  243332928
=== Run run_0000000_20190208_163140 matches between CNAF and LNF ===
```
If the -c option (enable checksum) is used, the program retrieves the checksum of each file from both sites: this can be very slow!

***

### TransferRun
TransferRun can be used to transfer all the files of a given run from one site to another. The [**parallel** package](https://www.gnu.org/software/parallel) is used to parallelize the copy process and must therefore be installed on the CDR server.

The tool syntax is:
```
[leonardi@padmeui cdr]$ ./TransferRun -h
TransferRun -R run_name [-S src_site] [-D dst_site] [-s src_dir]  [-d dst_dir] [-j jobs] [-h]
  -R run_name     Name of run to recover
  -S src_site     Source site. Default: CNAF
  -D dst_site     Destination site. Default: LNF
  -s src_dir      Path to data directory if source is LOCAL, name of data server if source is DAQ.
  -d dst_dir      Path to data directory if destination is LOCAL, name of data server if destination is DAQ.
  -j jobs         Number of parallel jobs to use. Default: 20
  -h              Show this help message and exit
  Available sites:   ['LNF', 'LNF2', 'CNAF', 'CNAF2', 'LOCAL', 'DAQ', 'KLOE']
  Available DAQ servers: ['l1padme3', 'l1padme4']
```
Please note that:
- The KLOE tape library is not supported as a source site as it requires special access procedures.
- The program does not include an internal check that the files were correctly copied: when TransferRun finsihes, it is recommended to use VerifyRun to verify if the two copies of the run are consistent. If not, the TransferRun command can be re-issued and it will try to transfer all missing files.
