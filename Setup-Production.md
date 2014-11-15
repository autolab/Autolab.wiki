1. Install Apache.

2. [Setup Autolab](https://github.com/autolab/Autolab/wiki/Installing-Development-Environment-on-Ubuntu). Some modifications for the first few steps:
 * Login as Apache user before installing rbenv and ruby-build.
 * [Install rbenv](https://github.com/sstephenson/rbenv). If you are getting a `Permission denied` error when you restart the shell, add `export RBENV_ROOT="$HOME/rbenv"` before `rbenv init -` in .bash_profile (or .bashrc if you use Ubuntu).
 * [Install ruby-build](https://github.com/sstephenson/ruby-build#readme). If you set `RBENV_ROOT` in the last step, clone the ruby-build plugin to `$HOME/rbenv/plugins` instead.
 * Follow the [Setup Autolab](https://github.com/autolab/Autolab/wiki/Installing-Development-Environment-on-Ubuntu) guide to install Ruby and Rails. Make sure development runs before going to the next step.

3. Setup Autolab VirtualHost at port 443. Here's what our VirtualHost config file look like:
 ```
 <VirtualHost _default_:443>

	DocumentRoot /path/to/Autolab/public
	<Directory /path/to/Autolab/public>
		Allow from all
		AllowOverride all
		Options -MultiViews
	</Directory>

 	#   Uncomment these two lines if you want to 
	#   customize log path
	#ErrorLog /path/to/error_log
	#CustomLog /path/to/access_log combined

	#   SSL Engine Switch:
	#   Enable/Disable SSL for this virtual host.
	SSLEngine on

	#   A self-signed (snakeoil) certificate can be created by installing
	#   the ssl-cert package. See
	#   /usr/share/doc/apache2.2-common/README.Debian.gz for more info.
	#   If both key and certificate are stored in the same file, only the
	#   SSLCertificateFile directive is needed.
	SSLCertificateFile    /path/to/certificate.pem
	SSLCertificateKeyFile /path/to/certificate.key

 </VirtualHost>
 ```

4. Install passenger for Autolab: `gem install passenger`. Then execute `passenger-install-apache2-module` to install passenger Apache module. Follow the on-screen instructions to load passenger in Apache.

5. At this time you should be able to see Autolab running on the HTTPS port. (run `RAILS_ENV=production rake assets:precompile) if you can't see images on the website.
