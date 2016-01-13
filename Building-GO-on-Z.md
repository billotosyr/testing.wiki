# Building GO (master) on Z

## On a machine with an Intel or AMD processor (SLES 12 or RHEL 7.x):
1. Create directory for Intel compiler
    ```
mkdir $HOME/go1.5.2
cd $HOME/go1.5.2
    ```

2. Download binary Intel compiler
    ```
wget https://storage.googleapis.com/golang/go1.5.2.linux-amd64.tar.gz
tar xvfz go1.5.2.linux-amd64.tar.gz
    ```

3. Clone GO for Linux on Z repository
    ```
cd $HOME
git clone git@github.com:linux-on-ibm-z/go.git
    ```

4. Build bootstrap compiler
    ```
export GOROOT_BOOTSTRAP=$HOME/go1.5.2/go 
cd $HOME/go/src 
GOOS=linux GOARCH=s390x ./bootstrap.bash
    ```

##Switch to a Z machine (SLES12 or RHEL7.x):
*__NOTE__: If you don't have a filesystem shared with the AMD64 machine 
then deep copy $HOME/go-linux-s390x-bootstrap
to $HOME on the Z machine and re-execute the following command:*
```
cd $HOME
git clone git@github.com:linux-on-ibm-z/go.git
```

6. Build GO compiler on Z and run tests:
    ```
export GOROOT_BOOTSTRAP=$HOME/go-linux-s390x-bootstrap
cd $HOME/go/src
./all.bash
    ```

7. Set path to use new compiler
    ```
export PATH=$HOME/go/bin:$PATH
    ```

