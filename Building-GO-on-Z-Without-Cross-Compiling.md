# Building Go on z

These instructions describe how to build version 1.6 of Go for IBM Linux on z Systems running SLES 12 or RHEL 7.x. Ubuntu 16.0.4 is already distributed with a go 1.6 compiler. These instructions do no require you to download an x86 binary or to cross compile from an x86 machine. All the steps are completed on a Linux on Z server.

Building Go for IBM Linux on z Systems is a three stage process:

1. Download and unpack a go compiler from the Ubuntu Launchpad
2. Use this compiler to generate a boostrap compiler
2. Use the resulting bootstrap compiler to build the Go tool-chain for Linux on z

#### Step 1: Download and unpack a go compiler from the Ubuntu Launchpad
1. Create a directory, for example $HOME/ubuntu
2. cd to that directory and execute this command 

   ```
wget http://launchpadlibrarian.net/253551511/golang-1.6-go_1.6.1-0ubuntu1_s390x.deb
    ```
3. Execute the following commands in that directory

   ```
ar -x golang-1.6-go_1.6.1-0ubuntu1_s390x.deb 
tar -xvf data.tar.xz
rm usr/lib/go-1.6/src
    ```
4. Change to your $HOME directory and execute the following

   ```
git clone git@github.com:linux-on-ibm-z/go.git
    ```
5. Execute

   ```
cp -r $HOME/go/src $HOME/ubuntu/usr/lib/go-1.6/
    ```