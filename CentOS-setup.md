## vm/os

    VirtualBox-5.0.4-102546-Win.exe  
    CentOS-6.7-x86_64-minimal.iso  

## virtualbox

network > portforwarding 

|host port|guest port| 
|----:|---:| 
|10022|22  | 
|18080|8080| 
|18080|80  | 

## network

### ipcfg-eth0
 
    $ vi /etc/sysconfig/network-scripts/*eth0

      ONBOOT=yes

    $ service network restart;  

### iptables off

    $ service iptables stop;  
    $ chkconfig iptables off

### proxy

    $ vi /etc/profile 

      export http_proxy=http://192.168.56.1:8080  
      export https_proxy=http://192.168.56.1:8080  

    $ source /etc/profile;  
    $ echo $https_proxy;  

### install 

    $ yum -y install wget git

### git
    $ git version 
        git version 1.7.1
    $ git config --global user.name user  
    $ git config --global user.email user@example.com  
