# Simon's Installation Guide

1. Install Racket 6.7.  On Ubuntu: add the PPA: https://launchpad.net/~plt/+archive/ubuntu/racket
2. Install m4, autoconf, cmake.  On Ubuntu: `sudo apt install m4 autoconf cmake`
3. `bash INSTALL`
4. `cd _build && sudo make install`
5. Generate a (blank) config file: `sudo touch /usr/local/etc/seashell_config.rkt`
6. Create a `seashell_keys` directory: `sudo mkdir /usr/local/etc/seashell_keys`
7. Generate a self-signed cert: `cd /usr/local/etc/seashell_keys && sudo openssl req -x509  -days 365 -newkey rsa:2048 -keyout seashell_prv.pem -out seashell_pub.pem -nodes`
8. Copy the default configuration into `/usr/local/etc/seashell_config.rkt` from https://www.student.cs.uwaterloo.ca/~cs136/seashell/docs/administrative.html#%28part._.Organization%29
9. Edit the config to match `seashell_config.rkt` below.
10. Copy the entry for `localhost` from `.ssh/known_hosts` to `/usr/local/etc/seashell_hosts`
11. install apache2.  On Ubuntu: `sudo apt install apache2`
12. `sudo a2enmod ssl`
13. `sudo a2enmod rewrite`
14. `sudo a2enmod cgi`
15. Edit `/etc/apache2/conf-available/serve-cgi-bin.conf` and `/etc/apache2/sites-enabled/000-default.conf` as shown below.
16. `service apache2 restart`
17. Go to `https://localhost/frontend/index.html` and add a security exception for the site.
18. (ON FIREFOX) Login will still fail, because it uses a websocket on a random high port.  You'll need to go to watch the browser console and figure out which port it's using, then go to `https://localhost:PORTGOESHERE` and add ANOTHER security exception for that port.


`seashell_config.rkt`:
```
((ssl-key "/usr/local/etc/seashell_keys/seashell_prv.pem")
 (ssl-cert "/usr/local/etc/seashell_keys/seashell_pub.pem")
 (host ("localhost")))
```

`/etc/apache2/conf-available/serve-cgi-bin.conf`:
```
<IfModule mod_alias.c>
	<IfModule mod_cgi.c>
		Define ENABLE_USR_LIB_CGI_BIN
	</IfModule>

	<IfModule mod_cgid.c>
		Define ENABLE_USR_LIB_CGI_BIN
	</IfModule>

	<IfDefine ENABLE_USR_LIB_CGI_BIN>
		ScriptAlias /frontend/cgi-bin/ /usr/local/cgi-bin/
		<Directory "/usr/local/cgi-bin">
			AllowOverride None
			Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
			Require all granted
		</Directory>
	</IfDefine>
</IfModule>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```

`/etc/apache2/sites-enabled/000-default.conf`:
```
<VirtualHost *:80>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	#ServerName www.example.com

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html

    <Directory "/var/www/html">
		AllowOverride None
		Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
        Require all granted
    </Directory>

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

    #AddHandler cgi-script .cgi
    #Options +ExecCGI

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>
<VirtualHost *:443>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	#ServerName www.example.com

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html

    <Directory "/var/www/html">
		AllowOverride None
		Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
        Require all granted
    </Directory>

    SSLEngine On
    SSLCertificateFile /usr/local/etc/seashell_keys/seashell_pub.pem
    SSLCertificateKeyFile /usr/local/etc/seashell_keys/seashell_prv.pem
    
    <Location />
    	SSLRequireSSL On
        SSLVerifyClient optional
        SSLVerifyDepth 1
        SSLOptions +StdEnvVars +StrictRequire
    </Location>

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

    #AddHandler cgi-script .cgi
    #Options +ExecCGI

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```