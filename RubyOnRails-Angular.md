Welcome to the RubyOnRails-Angular-CRUD-Operation wiki!

used link : https://medium.com/@briganenser/connect-rails-angularjs-618642683205#.kag4f3pjy

https://www.nopio.com/blog/angularjs-rubyonrails-tutorial/

https://stackoverflow.com/questions/39998961/find-index-of-the-object-an-array-angularjs

https://www.youtube.com/watch?v=fHeK64qGGvE&t=617s    

https://stackoverflow.com/questions/30013618/angular-module-run-referenceerror-location-is-not-defined

http://www.javasavvy.com/angularjs-table-form-edit-tutorial/

https://stackoverflow.com/questions/23963018/rvm-is-not-a-function-selecting-rubies-with-rvm-use-will-not-work

**install redis :**
https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-redis-on-ubuntu-18-04



1. rails new angular_crud
2. cd angular_crud/
3. nano Gemfile
4.bundle install
5. sudo apt-get install npm
6. sudo npm install -g bower
7. bower --version
     1.8.8
8. bower install angular#1.3.13


## issue:
1. => Booting Puma
=> Rails 6.0.0.rc2 application starting in development 
=> Run `rails server --help` for more startup options
FATAL: Listen error: unable to monitor directories for changes.
Visit https://github.com/guard/listen/wiki/Increasing-the-amount-of-inotify-watchers for info on how to fix this.
Exiting

solution.  https://github.com/guard/listen/wiki/Increasing-the-amount-of-inotify-watchers
commands - cat /proc/sys/fs/inotify/max_user_watches

<pre>
$sudo sysctl fs.inotify.max_user_watches=524288
$sudo sysctl -p
</pre>

ser permanent
<pre>
$ echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
$ sudo sysctl -p
</pre>

2. uninstall rails
 
<pre>gem uninstall rails
gem uninstall railties</pre>

**issue:**

1.Gem::Ext::BuildError: ERROR: Failed to build gem native extension.

2.An error occurred while installing ruby-filemagic (0.7.1), and Bundler cannot continue.
Make sure that `gem install ruby-filemagic -v '0.7.1' --source 'https://rubygems.org/'` succeeds before bundling.

solution:

sudo apt-get install libmagic-dev

**issue**

Traceback (most recent call last):
bin/rails: No such file or directory @ rb_sysopen - /home/rohini/Git/TreeniProjects/treeni-data-management/config/mongoid.yml (Errno::ENOENT)

solution : created file mongoid.yml inside config....copy data from mongoid.yml.example and paste into created file


**issue**

bin/rails: No such file or directory @ rb_sysopen - /home/rohini/Git/TreeniProjects/treeni-data-management/config/redis.yml (Errno::ENOENT)

solution : created file redis.yml 

**issue**

  Your Yarn packages are out of date!
  Please run `yarn install` to update.

**issue**

rohini@rohini:~/Git/TreeniProjects/treeni-data-management$ rvm list
=* ruby-2.4.0 [ x86_64 ]

<pre># => - current
# =* - current && default
#  * - default</pre>
rohini@rohini:~/Git/TreeniProjects/treeni-data-management$ `rvm use 2.4.0`

RVM is not a function, selecting rubies with 'rvm use ...' will not work.

You need to change your terminal emulator preferences to allow login shell.
Sometimes it is required to use `/bin/bash --login` as the command.
Please visit https://rvm.io/integration/gnome-terminal/ for an example.

solution: 

rohini@rohini:~/Git/TreeniProjects/treeni-data-management$ <pre>source ~/.rvm/scripts/rvm</pre>

rohini@rohini:~/Git/TreeniProjects/treeni-data-management$ `rvm use 2.4.0`

rohini@rohini:~/Git/TreeniProjects/treeni-data-management$ `bundle install`





