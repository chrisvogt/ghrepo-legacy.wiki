### Highlights & Features

This example project was created with [your convenience](http://imgs.xkcd.com/comics/automation.png) in mind. 

**Get started quickly** using the project's Vagrant box, [Scotch Box](https://scotch.io). A [provisioning script](/bootstrap.sh) is provided to automate all of the trivial tasks that go into configuring the project. Run `vagrant up` and navigate to your local instance at [http://192.168.33.10](http://192.168.33.10).

**Managed packages** help keep the codebase nice and slim. This project uses [Bower](http://bower.io) to manage front-end packages and [Composer](https://getcomposer.org) to manage the app requirements.

**Static views included** for your review and in case you wish to work them into another template engine. It is recommended to use [Jekyll](http://jekyllrb.com) on your host to preview live edits to these files, but as an alternative you can always run Jekyll from the virtual machine using `jekyll serve --host 0.0.0.0` and then nagivate to [http://192.168.33.10:4000](http://192.168.33.10:4000).

### Requirements

* PHP 5.4+
* Ruby 1.9+
* Composer
* Bower
* MariaDB or MySQL
* Jekyll (_opt_)