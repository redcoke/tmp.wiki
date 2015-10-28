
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
```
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
```
{
        "run_list" : [
                "recipe[hello]"
        ]
}
```

### solo.rb
```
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