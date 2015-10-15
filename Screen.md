
## install

    $ yum -y install screen

## commands

### to Start

    $ screen -S hoge  

### session list

    $ screen -ls
    There are screens on:
            4766.hoge  (Attached)
            4756.fuga  (Attached)
            4778.piyo  (Attached)
    3 Sockets in /var/run/screen/S-root.

### kill session

    $ screen -S hoge -X quit

## shortcut

### split

split

    [ctrl]+a S

move

    [ctrl]+a [tab]

quit

    [ctrl]+a Q

## link

http://dotnsf.blog.jp/archives/1003331169.html
