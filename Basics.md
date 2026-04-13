# The Basics

## What is SIPVicious?

SIPVicious suite is a set of tools that can be used to audit SIP based VoIP systems.
It currently consists of five tools:
* svmap - this is a sip scanner. Lists SIP devices found on an IP range
* svwar - identifies active extensions on a PBX
* svcrack - an online password cracker for SIP PBX
* svreport - manages sessions and exports reports to various formats
* svcrash - attempts to stop unauthorized svwar and svcrack scans

## Requirements

### Python

SIPVicious works on any system with a standard Python 3 interpreter.

### Operating System

It has been tested on the following systems and have been found to work well:
* Linux
* Mac OS X
* Windows

Feel free to [report](https://github.com/enablesecurity/sipvicious/issues/) any bugs you might encounter.

### Dependencies

SIPVicious mostly relies on the Python standard library, but some features need extra packages:
- [scapy](https://pypi.org/project/scapy/) - Required for `sipvicious_svcrash --auto` and other packet-spoofing workflows.
- [reportlab](https://pypi.org/project/reportlab/) - Required to export reports as PDF with `sipvicious_svreport`.
- [dnspython](https://pypi.org/project/dnspython/) - Required for SRV lookups with `sipvicious_svmap --srv`.

Rest of the Python libraries used by `sipvicious` are standard libraries which come pre-installed with a Python 3.x interpreter.

## Installation

> If you're using some Debian based distros like Kali Linux, you will find pre-built packages. To install, just simply type in `apt-get install sipvicious`.

For other distros, you got 2 options:  

- Installing via `git`:
    - Clone the repository locally and navigate to the directory:
    ```
    git clone https://github.com/enablesecurity/sipvicious.git
    cd sipvicious/
    ```
    - Setup the tool:
    ```
    python3 -m pip install .
    ```
    - Fire-up the scripts one by one:
    ```
    sipvicious_svmap --help
    sipvicious_svcrack --help
    sipvicious_svcrash --help
    sipvicious_svwar --help
    sipvicious_svreport --help
    ```
- Installing via `pip`:
    - Simply using `python3 -m pip install sipvicious` should do.

For more info on getting started, head over to the [Getting Started](https://github.com/enablesecurity/sipvicious/wiki/Getting-Started) section.
