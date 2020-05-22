# quiz-us-server onboarding

We use Rails for the server side API

## OSX

Install rbenv for managing ruby versions

* brew install rbenv

Install ruby version 2.6.3 (see quiz-us-server/.ruby_version for the version we use)

* rbenv install 2.6.3

Install bundler for ruby dependency management

* gem install bundler

Install all of our projects gems

* cd quiz-us-server && bundler install
    * bundle install should also install rails for you
* During this step I ran into the issue below. To fix it I manually installed postgres brew install postgresql and then re ran bundler install
```sh
No pg_config... trying anyway. If building fails, please try again with
--with-pg-config=/path/to/pg_config
checking for libpq-fe.h... no
Can't find the 'libpq-fe.h header
*** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary
libraries and/or headers.  Check the mkmf.log file for more details.  You may
need configuration options.
```
Start the server to try and interact with it

* rails server, but I get the following error, so probably need to start up local postgresql server

![start up error](https://user-images.githubusercontent.com/18567829/82676374-23539c00-9bfb-11ea-9944-2a647eb159dc.png)
