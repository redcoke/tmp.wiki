# install
yum -y install wget httpd mysql-server php php-xml php-gd php-mysql php-devel php-mbstring git php-pear;  

# setup httpd

vi /etc/httpd/conf/httpd.conf  

    334 # AllowOverride controls what directives may be placed in .htaccess files.
    335 # It can be "All", "None", or any combination of the keywords:
    336 #   Options FileInfo AuthConfig Limit
    337 #
    338     AllowOverride All

/etc/rc.d/init.d/httpd start  
chkconfig httpd on  

# setup MySQL
vi /etc/my.cnf;

    [mysql]  
    character-set-server = utf8

/etc/rc.d/init.d/mysqld start  
chkconfig mysqld on  
mysql_secure_installation;  

> set root's password = root

mysql -u root -proot;  

    mysql> create database drupal_db;  
    mysql> grant all privileges on drupal_db.* to 'drupal'@'localhost' identified by 'drupal';  
    mysql>  exit


# setup Git
git config --global user.name "user"  
git config --global user.email user@example.com  

# drush

pear channel-discover pear.drush.org;  
pear install drush/drush; 

# drupal

cd /var/www/html;  
wget http://ftp.drupal.org/files/projects/drupal-7.34.tar.gz;  
tar xzvf drupal-7.34.tar.gz;  
mv drupal-7.34 drupal;  
chown -R apache:apache drupal;  

cd /var/www/html/drupal;  
drush site-install minimal --account-name=admin --account-pass=admin --db-url=mysql://root:root@localhost/drupal_db --site-name=xxxx;  

http://localhost/drupal