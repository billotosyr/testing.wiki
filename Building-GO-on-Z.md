On an AMD64 machine (SLES 12 or RHEL 7.x): 
+ *ensure RHEL 6.5 is installed*  
>         cat /etc/redhat-release

mkdir $HOME/go1.5.2 
cd $HOME/go1.5.2 
wget https://storage.googleapis.com/golang/go1.5.2.linux-amd64.tar.gz 
tar xvfz go1.5.2.linux-amd64.tar.gz 
export GOROOT_BOOTSTRAP=$HOME/go1.5.2/go 
cd $HOME 
git clone git@github.com:linux-on-ibm-z/go.git 
export GOROOT=$HOME/go 
cd $HOME/go/src 
GOOS=linux GOARCH=s390x ./bootstrap.bash 
  
switch to a Z machine (SLES12 or RHEL7.x): 
(If you don't have a filesystem shared with the AMD64 machine then deep copy $HOME/go-linux-s390x-bootstrap to $HOME on the Z machine and re-execute 
cd $HOME 
git clone git@github.com:linux-on-ibm-z/go.git) 
  
export GOROOT_BOOTSTRAP=$HOME/go-linux-s390x-bootstrap 
export GOROOT=$HOME/go 
cd $HOME/go/src 
./make.bash 
export PATH=$GOROOT/pkg/tool/linux_s390x:$GOROOT/bin:$PATH 