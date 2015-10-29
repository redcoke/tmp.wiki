
### install
```
wget https://opscode-omnibus-packages.s3.amazonaws.com/el/6/x86_64/chefdk-0.9.0-1.el6.x86_64.rpm
rpm -ivh chefdk-0.9.0-1.el6.x86_64.rpm
```

### get template
```
git clone http://guthub.com/opscode/chef-repo.git
```

### knife config
```
knife configure

WARNING: No knife configuration file found
Where should I put the config file? [/root/.chef/knife.rb]
Please enter the chef server URL: [https://cent:443]
Please enter an existing username or clientname for the API: [root]
Please enter the validation clientname: [chef-validator]
Please enter the location of the validation key: [/etc/chef-server/chef-validator.pem]
Please enter the path to a chef repository (or leave blank):
*****
You must place your client key in:
  /root/.chef/root.pem
Before running commands with Knife!
*****
You must place your validation key in:
  /etc/chef-server/chef-validator.pem
Before generating instance data with Knife!
*****
```

### create cookbooks
```
knife cookbook create hello -o cookbooks

** Creating cookbook hello in /root/chef-repo/cookbooks
** Creating README for cookbook: hello
** Creating CHANGELOG for cookbook: hello
** Creating metadata for cookbook: hello
```

### edit recipies
``` ruby
vi cookbooks/hello/recipes/default.rb

#
# Cookbook Name:: hello
# Recipe:: default
#
# Copyright 2015, YOUR_COMPANY_NAME
#
# All rights reserved - Do Not Redistribute
#
log "Hello, Chef!"
chef-solo -c solo.rb -j ./localhost.json

```

### localhost.json
vi localhost.json
``` json
{
        "run_list" : [
                "recipe[hello]"
        ]
}
```

### solo.rb
``` ruby
vi solo.rb
file_cache_path "/tmp/chef-solo"
cookbook_path ["/root/chef-repo/cookbooks"]
```

### exec 
```
chef-solo -c solo.rb -j ./localhost.json

Starting Chef Client, version 12.5.1
Compiling Cookbooks...
Converging 2 resources
Recipe: hello::default
  * log[Hello, Chef!] action write
  
  * yum_package[httpd] action install
    - install version 2.2.15-47.el6.centos of package httpd

Running handlers:
Running handlers complete
Chef Client finished, 2/2 resources updated in 11 seconds

```

default.rb にちょこっと追記してみた

``` ruby
%w{mysql mysql-server}.each do |pkg|
  package pkg do
    action :install
  end
end

service "mysqld" do
  action [ :enable, :start ]
end

execute "set root password" do
  command "mysqladmin -u root password root"
  only_if "mysql -u root -e 'show databases;'"
end
```

結果
```
[root@localhost chef-repo]# chef-solo -c solo.rb -j ./localhost.json
Starting Chef Client, version 12.5.1
Compiling Cookbooks...
Converging 6 resources
Recipe: hello::default
  * log[Hello, Chef!] action write
  
  * yum_package[httpd] action install (up to date)
  * yum_package[mysql] action install
    - install version 5.1.73-5.el6_6 of package mysql
  * yum_package[mysql-server] action install
    - install version 5.1.73-5.el6_6 of package mysql-server
  * service[mysqld] action enable
    - enable service service[mysqld]
  * service[mysqld] action start
    - start service service[mysqld]
  * execute[set root password] action run
    - execute mysqladmin -u root password root

Running handlers:
Running handlers complete
Chef Client finished, 6/7 resources updated in 22 seconds
[root@localhost chef-repo]# mysql -u root -proot
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 4
Server version: 5.1.73 Source distribution

Copyright (c) 2000, 2013, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| test               |
+--------------------+
3 rows in set (0.00 sec)

mysql> quit
Bye

```
すげー、超簡単に入った。
