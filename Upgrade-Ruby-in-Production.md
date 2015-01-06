1. cd into /opt/autolab/build/Autolab as root and switch to user "www-data" with `su www-data`
2. run `rbenv install 2.2.0`
3. run `gem install bundler` and `bundle update` and `gem install passenger`
4. run `passenger-install-apache2-module`, got the following config:

    ```
    LoadModule passenger_module /var/www/.rbenv/versions/2.2.0/lib/ruby/gems/2.2.0/gems/passenger-4.0.57/buildout/apache2/mod_passenger.so
    <IfModule mod_passenger.c>
      PassengerRoot /var/www/.rbenv/versions/2.2.0/lib/ruby/gems/2.2.0/gems/passenger-4.0.57
      PassengerDefaultRuby /var/www/.rbenv/versions/2.2.0/bin/ruby
    </IfModule>
    ```

5. Switch to root user
6. Replace /etc/apache2/mods-available/passenger.load with 

    ```
    LoadModule passenger_module /var/www/.rbenv/versions/2.2.0/lib/ruby/gems/2.2.0/gems/passenger-4.0.57/buildout/apache2/mod_passenger.so
    ```
7. Replace /etc/apache2/mods-available/passenger.conf with

    ```
    <IfModule mod_passenger.c>
      PassengerRoot /var/www/.rbenv/versions/2.2.0/lib/ruby/gems/2.2.0/gems/passenger-4.0.57
      PassengerDefaultRuby /var/www/.rbenv/versions/2.2.0/bin/ruby
    </IfModule>
    ```
8. run `a2enmod passenger` and `service apache2 restart`