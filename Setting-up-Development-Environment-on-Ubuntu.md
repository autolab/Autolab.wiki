1. Install rbenv (Basic GitHub Checkout method): [Github rbenv](https://github.com/sstephenson/rbenv)

2. Install ruby-build (as an rbenv plugin): [Github ruby-build](https://github.com/sstephenson/ruby-build)
	```sh
	git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
	```

	_(You might need to restart your shell at this point in order to start using your newly installed rbenv)_
3. Install the version of ruby in the text file `.ruby-version`:
	```sh
	rbenv install $(cat .ruby-version)
	```
 At this point, confirm that `rbenv` is working (depending on your shell, you might need to logout and log back in):

  ```
  $ which ruby
  ~/.rbenv/shims/ruby

  $ which rake
  ~/.rbenv/shims/rake
  ```

4. Install `bundler`:

  ```
  gem install bundler
  rbenv rehash
  ```

5. Install MySQL (if it's not already installed). It should come pre-installed
   with Ubuntu 12.04 and up, but you can install it manually with

  ```sh
  sudo apt-get install mysql-server
  ```

  or verify that it's in the list of installed packages with

  ```sh
  dpkg --get-selections | grep mysql
  ```

6. `cd` into `Autolab/` and install the required gems:

  ```sh
  bundle install
  ```
  You need to have MySQL installed before installing these gems.


7. Configure your database next. You need to fill the `username` and `password` fields on 		`config/database.yml.template` and rename it to `config/database.yml.template`. Depending on how you installed MySQL, you may also have to change the `socket` field.

8. Create and initialize the database tables:

  ```sh
  bundle exec rake db:create
  bundle exec rake db:migrate
  ```
  Do not forget to use `bundle exec` in fron of every rake/rails command.

9. (Optional) Populate dummy data for development purposes:

  ```sh
  rake autolab:populate
  ```

	(#TODO: make it so that setup.sh initiates the directories)


8. Start rails server:

  ```sh
  bundle exec rails s -p 3000
  ```

9. Go to <yoururl>:3000 to see if the application is running. You can use the `Developer Login` option with the email "admin@foo.bar" (assuming you autopopulated some testing data).
