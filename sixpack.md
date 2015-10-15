# Sixpack

https://github.com/seatgeek/sixpack

# Environment

## apache/gcc/python install

    $ yum -y install httpd gcc python python-devel python-setuptools curl git wget;

## redis
    $ cd ~
    $ wget http://download.redis.io/releases/redis-2.8.12.tar.gz;
    $ tar xzf redis-2.8.12.tar.gz;
    $ cd redis-2.8.12/;
    $ make;
    $ sudo make install;

### redis.conf

    $ cp redis.conf /etc/; 
    $ vi /etc/redis.conf;
    daemonize yes
    logfile /var/log/redis.log

### startUp redis

    $ redis-server


## sixpack

    $ git clone https://github.com/seatgeek/sixpack.git
    $ cd sixpack
    $ python setup.py install
    $ easy_install pip;
    $ pip install sixpack;

### startUp sixpack

    $ cd ~/sixpack
    $ sixpack &
    $ sixpack-web &

### access

http://localhost:5001 

http://localhost:5000


                 ,-"-.__,-"-.__,-"-..
                ( C>  )( C>  )( C>  ))
               /.`-_-'||`-_-'||`-_-'/
              /-"-.--,-"-.--,-"-.--/|
             ( C>  )( C>  )( C>  )/ |
            (|`-_-',.`-_-',.`-_-'/  |
             `-----++-----++----'|  |
             |     ||     ||     |-'
             |     ||     ||     |
             |     ||     ||     |
              `-_-'  `-_-'  `-_-'
        https://github.com/seatgeek/sixpack
 
http://localhost:5000/participate?experiment=test01&alternatives=red&alternatives=blue&client_id=aaa  
http://localhost:5000/convert?experiment=test01&client_id=aaa  

# link

http://qiita.com/n0bisuke/items/2448010c0dfaf8a20167  
http://qiita.com/etsu60/items/c89cd09428515930ab6d  