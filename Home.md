# Welcome to CatStrace

CatStrace is a content-aware tracer implemented in Python that executes the Strace command to trace an application’s execution.
It uses the strace tool to capture the applications request and parses the collected information into socket (_connect, accept, send, receive_) and disk (_open, read, write_) events and saves them to a file (_CatLog_).

## Features

* Collection and parsing of applications requests
* Summarization of the requests' content for storage space savings purposes

## How it works

CatStrace architecture has two main components: the _collector_ and the _handler_.
The _collector_ module runs the Strace command and collects the system calls issued by the target system.
The _handler_ module parses the Strace output and generates a _CaTlog_ file with the resultant events.

CatStrace has the option to summarize the contents of the system call buffers and save only its signatures. This summarization process is done at the _SigComp_ submodule after the system call is parsed into an Event by the _Parser_ submodule.

<p align="center">
  <img width="800" src="https://github.com/taniaesteves/catstrace/blob/ee0ce4a48b6f37d930f1d33f56d44a839085c380/CatStrace-architecture.png">
</p>

CatStrace can be used for parsing strace output. In this case, the strace command is run separately, and once finished, its output is passed to CatStrace. Alternatively, it can be used to run Strace and parse its output at runtime (live mode).

