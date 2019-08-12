Welcome to the RubyOnRails-Angular-CRUD-Operation wiki!

used link : https://medium.com/@briganenser/connect-rails-angularjs-618642683205#.kag4f3pjy

https://www.nopio.com/blog/angularjs-rubyonrails-tutorial/

https://stackoverflow.com/questions/39998961/find-index-of-the-object-an-array-angularjs

https://www.youtube.com/watch?v=fHeK64qGGvE&t=617s    

https://stackoverflow.com/questions/30013618/angular-module-run-referenceerror-location-is-not-defined

http://www.javasavvy.com/angularjs-table-form-edit-tutorial/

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