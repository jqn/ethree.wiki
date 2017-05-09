Welcome to the ethree wiki!

These are detailed instructions to run this site locally.

#### Please have the following installed and configured

### Homebrew
- [HomeBrew](https://brew.sh/) `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

### Install Ruby

- Install rbenv - simple Ruby version manager - <br/>

`$ brew install rbenv ruby-build rbenv-gem-rehash`

- Add `~/.rbenv/bin` to your `$PATH` for access to the `rbenv`
command-line utility.


`$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile`

- Add `rbenv init` to your shell to enable shims and auto-completion.

`$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`

- Set the local version of Ruby

`$ rbenv install 2.1.2`

- Set the global version of Ruby

$ rbenv global 2.1.2

- Run `$ source ~/.bash_profile` and restart the terminal.

- Test your new ruby installation `$ gem install sass`<br/>
If you get a permissions error when installing sass,
somehow system ruby is still active.
Try restarting your terminal, or if it persists,
check for the items above in your `.bash_profile.`

### Install Node.js

`$ brew install node`

``$ echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bash_profile`

### Install PHP

PHP is already installed in Mac OS X but installing it with Homebrew offers the option to switch between PHP versions.

- Tap homebrew/dupes which has dependencies we need.<br/>
`$ brew tap homebrew/dupes`
- Tap homebrew/versions which has more dependencies we need.<br/>
`$ brew tap homebrew/versions`
- Then, run the following in your command-line.<br/>
`$ brew tap homebrew/homebrew-php`
- Once the tap is installed.<br/>
`$ brew install php53`<br/>
`$ brew install php54`<br/>
`$ brew install php55`<br/>

- Set up php.ini, if it doesn't already exist, by copying php.ini.default:

`$ sudo cp /etc/php.ini.default /etc/php.ini`

You may need to edit it to do things like increase memory.
- For drupal 8 install opcache. This is an example for php56.
`$ brew install php56-opcache`
`$ brew install php56-apcu`

### Apache

#### Use a built-in version
Apache is already installed in Mac OS X
- To start Apache run `$ sudo apachectl start`
- To stop `$ sudo apachectl stop`
- To restart `$sudo apachectl restart`

To test this, start Apache and go to http://localhost in a browser.<br/>
You should see **'It works!'**

#### Configure Apache
Tweak your httpd.conf `/private/etc/apache2/httpd.conf`

- Update the LoadModule call to use Homebrew's PHP. Add the following anywhere after the end of the LoadModule list of httpd.conf.

```php
# Brew PHP LoadModule
LoadModule php5_module /usr/local/opt/php55/libexec/apache2/libphp5.so
```
- Uncomment the mod_rewrite.so module definition so that it will be available<br/>

`LoadModule rewrite_module libexec/apache2/mod_rewrite.so`

- Install brew-php-select

`$ npm install -g brew-php-select`
- Change Document root to point to your user directory where your_user is the name of your user account:

`DocumentRoot "/Users/your_user/Sites"`
- Change the <Directory> tag reference:
`<Directory "/Users/your_user/Sites">`

- In that same <Directory> block you will find an AllowOverride setting, this should be changed as follows:

`AllowOverride All`
- Fix permissions for our home directory. By default Apache runs as the user _www and group _www.
```
User your_user
Group staff
```
- Create a Sites Folder `$ mkdir ~/Sites`
- Create a test index.html to see if everything is working.<br/>
`$ echo "<h1>Holy unicorns Batman!</h1>" > ~/Sites/index.html`

- Restart Apache `$ sudo apachectl restart`
- Go to httpd://localhost and you should see **Holy unicorns Batman!** instead of **it works!**


### Apache Virtual Hosts
Multiple virtual hosts is a very handy development option to set up various projects locally. This means you have project-specific URLs, for instance mysandbox.dev or my-awesome-site.local.

Uncomment the following lines in /etc/apache2/httpd.conf

`LoadModule vhost_alias_module libexec/apache2/mod_vhost_alias.so`

Add this line to the end of httpd.conf

`Include /Users/my_user/vhost.d`

Save the changes and restart Apache

Create a vhost.d directory in root

`$ cd`

`$ mkdir vhost.d`

Add your local site info to vhost.d

`$ touch vhost.d/ethree`

`$ subl vhost.d/ethree`

```
<VirtualHost *:80>
DocumentRoot "/Users/my_user/Sites/ethree"
ServerName ethree.dev
</VirtualHost>
```

You can also create your test site to make sure everything is working 
so far:

`$ touch vhost.d/mysandbox`

`$ subl vhost.d/mysandbox`

```
<VirtualHost *:80>
DocumentRoot "/Users/my_user/Sites/mysandbox"
ServerName mysandbox.dev
</VirtualHost>
```

`$ mkdir Sites/mysandbox`

`$ touch Sites/mysandbox/index.html`

`$ echo "<h1>Holy unicorns Batman! My new site is awesome!</h1>" > ~/Sites/index.html`

Edit your hosts file

`$ subl /etc/hosts`

Add the following

```
127.0.0.1 mysandbox.dev
127.0.0.1 ethree.dev
```

Example Hosts
```
##
# Host Database
#
# localhost is used to configure the loopback interface
# when the system is booting.  Do not change this entry.
##
127.0.0.1    localhost
255.255.255.255    broadcasthost
::1             localhost

127.0.0.1    mysandbox.dev
127.0.0.1    ethree.dev
```
Save your changes and restart Apache $ sudo apachectl restart

Point your browser to `mysandbox.dev` and you should see Holy unicorns Batman! My new site is awesome! instead of it works!


### Install and configure MySQL
#### Install mySQL
`$ brew install mysql`

##### MySQL is set up without a my.cnf file. You may want to create one at $ touch ~/.my.cnf with your preferred configuration settings.

Once last step. Some programs expect to find the mysql.sock file at /var and it isn't there by default. Using the terminal window:

`$ sudo mkdir /var/mysql`

`$ sudo ln -s /tmp/mysql.sock /var/mysql/mysql.sock`

Add a password to MySQL
`$ mysql_secure_installation`

Example .my.cnf
```
[mysqld]
#skip-external-locking
#
#default-storage-engine=InnoDB
#collation-server = utf8_unicode_ci
#init-connect='SET NAMES utf8'
#character-set-server = utf8

# Performance tuning
max_allowed_packet = 32M

#max_connections = 151
#max_user_connections = 151
#connect_timeout = 15

join_buffer_size = 12M
#read_buffer_size = 4M
#read_rnd_buffer_size = 8M
#sort_buffer_size = 6M
key_buffer = 384M
#myisam_sort_buffer_size = 64M

tmp_table_size = 128M
max_heap_table_size = 128M

#thread_stack = 256K
#thread_cache_size = 32
#thread_concurrency = 8
#
innodb_buffer_pool_instances = 1
innodb_buffer_pool_size = 1G
#innodb_additional_mem_pool_size = 20M
#innodb_log_file_size = 100M
#innodb_log_buffer_size = 64M
#innodb_flush_log_at_trx_commit = 1
#innodb_lock_wait_timeout = 50
# create a sepparate file for each InnoDB table
innodb_file_per_table = 1

query_cache_type = 1
query_cache_limit = 36M
query_cache_size = 256M

#wait_timeout = 600

#BUT, OS limit is 2560, so that's the real setting here.
#open_files_limit = 100000

log-error = /Users/myuser/logs/mysql.log
```

To connect to MySql server in the command line:

`$ mysql -u root -p`

To change the password

`$ SET PASSWORD = PASSWORD('new_password');`

### Install Drush
Before moving on to Drupal install Drush; a command line shell and Unix scripting interface for Drupal. This will set you apart as a Drupal developer and speed up your workflow.

`$ brew install drush`

To learn what you can do with drush checkout their documentation. One cool example is downloading Drupal with one commad $ drush dl drupal

[Drush Docs](http://www.drush.org/en/master/)

Install registry rebuild `$ drush dl registry_rebuild`

### Install Sass
`$ gem install sass`

### Finally clone this site:

`$ cd Sites`

`$ git clone https://github.com/jqn/ethree.git`

### Import the database tarball with SequelPro or any tool of your choice

### Unzip files tarball and drop the contents into ethree/sites/default



