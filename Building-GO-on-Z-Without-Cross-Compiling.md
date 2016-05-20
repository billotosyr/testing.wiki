# Building Go on z

These instructions describe how to build version 1.6 of Go for IBM Linux on z Systems running SLES 12 or RHEL 7.x. Ubuntu 16.0.4 is already distributed with a go 1.6 compiler. These instructions do no require you to download an x86 binary or to cross compile from an x86 machine. All the steps are completed on a Linux on Z server.

Building Go for IBM Linux on z Systems is a three stage process:

1. Download and unpack a go compiler from the Ubuntu Launchpad
2. Use this compiler to generate a boostrap compiler
2. Use the resulting bootstrap compiler to build the Go tool-chain for Linux on z

#### Step 1: Download and unpack a go compiler from the Ubuntu Launchpad