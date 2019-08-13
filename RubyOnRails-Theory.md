### bundle install

https://bundler.io/man/bundle-install.1.html

Install the gems specified in your Gemfile(5). If this is the first time you run bundle install (and a Gemfile.lock does not exist), Bundler will fetch all remote sources, resolve dependencies and install all needed gems.

If a Gemfile.lock does exist, and you have not updated your Gemfile(5), Bundler will fetch all remote sources, but use the dependencies specified in the Gemfile.lock instead of resolving dependencies.

If a Gemfile.lock does exist, and you have updated your Gemfile(5), Bundler will use the dependencies in the Gemfile.lock for all gems that you did not update, but will re-resolve the dependencies of gems that you did update. You can find more information about this update process below under CONSERVATIVE UPDATING.

###  Bower

Next we are going to connect bower to our application as our package manager.

Npm and Bower are both dependency management tools. But the main difference between both is npm is used for installing Node js modules but bower js is used for managing front end components like html, css, js etc.

Bower is a great dependency manager that's specially created to help you manage different frontend libraries. It reduces the time and energy you need to spend hunting around the web for libraries like Susy and jQuery by helping you install, update or delete them with a single command.

### What is difference between NPM and yarn?
Yarn is, like NPM, a package manager for Node.JS. It's faster and has more features than NPM. With yarn.lock file (similar to NPM's npm-shrinkwrap.json) all dependencies are locked on the exact version. Yarn uses (fast) proxies and (offline) caching to deliver your modules faster.


### Protect_from_forgery

https://medium.com/rubyinside/a-deep-dive-into-csrf-protection-in-rails-19fa0a42c0ef

https://nvisium.com/blog/2014/09/10/understanding-protectfromforgery.html

https://api.rubyonrails.org/classes/ActionController/RequestForgeryProtection/ClassMethods.html

