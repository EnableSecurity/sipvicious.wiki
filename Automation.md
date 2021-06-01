Since release 0.3.4, SIPVicious OSS provides a new functionality that eases the process of integration of the tool with automated testing systems and CI/CD pipelines.

All of three tools provided in the SIPVicious OSS toolset, namely `svmap`, `svcrack` and `svwar` standardize the following exit codes:

<table>
    <tr>
        <td align="center"><b>Code</b></td>
        <td align="center"><b>Description</b></td>
    </tr>
    <tr>
        <td align="center">0</td>
        <td align="center"><i>hakuna matata</i></td>
    </tr>
    <tr>
        <td align="center">10</td>
        <td align="center">command syntax or flag related errors</td>
    </tr>
    <tr>
        <td align="center">20</td>
        <td align="center">catch-all of errors</td>
    </tr>
    <tr>
        <td align="center">30</td>
        <td align="center">packet drops / network connectivity issues</td>
    </tr>
    <tr>
        <td align="center">40</td>
        <td align="center">security issue detected</td>
    </tr>
</table>

Each tool gives out a specific exit code from the above table after execution. `0` indicates perfect execution cycle. An exit code of `40` indicates that a security issue (username enumeration / cracked password) has been detected. Similarly, `30` indicates that the end target is probably not responding / there were network connectivity problems in between.

> __NOTE__: As an exception `svmap` does not return code `40` since detecting the presence of an element that talks SIP is not deemed as a security issue.

An exemplary way in which the toolset could be integrated is as below (from examples within [`autotest`](https://github.com/EnableSecurity/sipvicious/blob/master/autotest):
```bash
do_test() {
    $2
    if [ $? -ne $1 ]; then exit 1; fi
}

# see if the demo server is responding at all
do_test 0 "sipvicious_map demo.sipvicious.pro"
# try guessing some extensions
do_test 40 "sipvicious_svwar udp://demo.sipvicious.pro:5060 -e 1000-1200"
# cracking password for user 1000
do_test 40 "sipvicious_svcrack demo.sipvicious.pro -u 1000 -r 1400-1600"
```

In this case, the script checks that particular vulnerabilities are detected by looking for exit code 40, to ensure that the demo server is functional. In the case of an automated system for testing an RTC product or service, it is likely that the script would be rewritten so that all tools should return exit code 0.