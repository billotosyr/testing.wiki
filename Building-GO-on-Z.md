# Building Go on z

These instructions describe how to build the latest development version of Go for IBM Linux on z Systems running SLES 12 or RHEL 7.x.

Building Go for IBM Linux on z Systems is a two stage process:

1. Build the Go bootstrap tool on an Intel/AMD-based machine running an up-to-date version of Linux
2. Build the Go tool-chain on an IBM Linux on z System

For more generic information on how the Go bootstrapping process works take a look at this [blog entry](http://dave.cheney.net/2015/10/16/bootstrapping-go-1-5-on-non-intel-platforms).

## Build the Go bootstrap tool
To build the Go bootstrap tool you will need use an Intel/AMD-based machine running an up-to-date version of Linux. This guide has been tested on SLES 12 and RHEL 7.x.

1. Create a directory for the amd64 version of the Go tool-chain.
    ```
mkdir $HOME/go1.5.2
cd $HOME/go1.5.2
    ```

2. Download the amd64 Go tool-chain binary and extract it.
    ```
wget https://storage.googleapis.com/golang/go1.5.2.linux-amd64.tar.gz
tar xvfz go1.5.2.linux-amd64.tar.gz
    ```

3. Clone Go from the Linux on IBM z GitHub repository.
    ```
cd $HOME
git clone git@github.com:linux-on-ibm-z/go.git
    ```

4. Build bootstrap tool.
    ```
export GOROOT_BOOTSTRAP=$HOME/go1.5.2/go 
cd $HOME/go/src 
GOOS=linux GOARCH=s390x ./bootstrap.bash
    ```

## Build the Go tool-chain
To build the Go tool-chain you will need to have successfully built the Go bootstrap tool (see above). To build the Go tool-chain you will need to use an IBM Linux on z System running SLES 12 or RHEL 7.x.

*__NOTE__: If you don't have a filesystem shared with the AMD64 machine 
then deep copy $HOME/go-linux-s390x-bootstrap
to $HOME on the Z machine and re-execute the following command:*
```
cd $HOME
git clone git@github.com:linux-on-ibm-z/go.git
```

6. Build the Go tool-chain on z and run tests.
    ```
export GOROOT_BOOTSTRAP=$HOME/go-linux-s390x-bootstrap
cd $HOME/go/src
./all.bash
    ```

    *__NOTE__: If you most tests pass, but not quite all, then the Go tool-chain has probably compiled OK and you can proceed to the next step.*

7. Set path to use the new tool-chain.
    ```
export PATH=$HOME/go/bin:$PATH
    ```

