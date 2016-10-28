# Simon's Installation Guide

1. Install Racket 6.7.  On Ubuntu: add the PPA: https://launchpad.net/~plt/+archive/ubuntu/racket
2. Install m4, autoconf, cmake.  On Ubuntu: `sudo apt install m4 autoconf cmake`
3. `bash INSTALL`
4. `cd _build && sudo make install`
5. Generate a (blank) config file: `sudo touch /usr/local/etc/seashell_config.rkt`
6. Create a `seashell_keys` directory: `sudo mkdir /usr/local/etc/seashell_keys`
7. Generate a self-signed cert: `cd /usr/local/etc/seashell_keys && sudo openssl req -x509  -days 365 -newkey rsa:2048 -keyout seashell_prv.pem -out seashell_pub.pem -nodes`
8. Copy the default configuration into `/usr/local/etc/seashell_config.rkt` from https://www.student.cs.uwaterloo.ca/~cs136/seashell/docs/administrative.html#%28part._.Organization%29
9. Edit the config, set value of `ssh-key` to `/usr/local/etc/seashell_keys/seashell_prv.pem`
9. Edit the config, set value of `ssh-cert` to `/usr/local/etc/seashell_keys/seashell_pub.pem`
9. Edit the config, set value of `host` to `("localhost")`

`seashell_config.rkt`:
```
((ssl-key "/usr/local/etc/seashell_keys/seashell_prv.pem")
 (ssl-cert "/usr/local/etc/seashell_keys/seashell_pub.pem")
 (host ("localhost")))
```
