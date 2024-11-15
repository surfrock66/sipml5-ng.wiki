### Last updated 2022.02.02

We implemented [coturn](https://github.com/coturn/coturn) as our STUN/TURN server.  Our implementation uses Coturn 4.5.2r3 from the [Debian Sid repository](https://packages.debian.org/sid/coturn), though it was installed on an Ubuntu Server.  This was done as it is the only packaged deb of Coturn [with built in haproxy support](https://github.com/coturn/coturn/commit/ace903fd070c32a8c84e370775f718dc8038b5e9#diff-60dbf195108d10da17b29f605dda90236e8a7158a14456999add93d41ace8c68) for tunneling connections through a single port, though our testing never made this work.  The version in the Ubuntu repository should be fine, however we did not explicitly test with it.

Each configuration parameter is well defined in the [/etc/turnserver.conf](https://github.com/coturn/coturn/blob/master/examples/etc/turnserver.conf) file.  Our resultant configuration of our turnserver.conf file is the following, please refer to the actual config file for descriptions of each parameter:

```
listening-port=3478 # Default
tls-listening-port=5349 # Default
listening-ip=0.0.0.0
relay-ip=<< LAN IP >>
min-port=<< PUBLIC PORT RANGE LOWER LIMIT >>
max-port=<< PUBLIC PORT RANGE UPPER LIMIT >>
verbose
fingerprint
lt-cred-mech
server-name=<< FULL PUBLIC ADDRESS, NAME.ORGNAME.TLD >>
user=<< TURN USER NAME >>:<< TURN USER PASSWORD >>
userdb=/var/turnserver/turndb
realm=<< SIP REALM >>
cert=/etc/ssl/certs/<< SSL CERT FILE >>
pkey=/etc/ssl/private/<< SSL CERT KEY FILE >>
no-stdout-log
log-file=/var/log/turnserver/turn.log
simple-log
no-multicast-peers
cli-ip=127.0.0.1
cli-port=5766
cli-password=<< CLI PASSWORD >>
web-admin
web-admin-ip=<< LAN IP >>
web-admin-port=8080
```

There are several potential gotchas which we encountered and need to be addressed:
1. The /var/turnserver directory must be completely writeable by the account running the turnserver.  By default the package creates a "turnserver" user account, /var/turnserver should be owned by turnserver:turnserver with 755 permissions.
2. The SSL certificate and keyfile will not be accessible to the turnserver user.  We recommend creating a "ssl-cert" group, changing ownership of /etc/ssl/private and all files within to "root:ssl-cert", ensuring the permissions on that folder are 710, ensure the permissions on private keys inside that folder are 640, and lastly making sure that the turnserver user is a member of the ssl-cert group.
3. In order to log to a dedicated location, create a directory at /var/log/turnserver, grant ownership to turnserver:turnserver, and set permissions to 755.
4. Several ports must be forwarded to turn server for it to be accessible from outside the LAN.  The entire UDP port range configured above must be forwarded to the server, and the tls-listening-port defined in the config.
5. If you are using a firewall like iptables or ufw, you will need to allow all ports you have selected.

Lastly, you will need to use the "turnadmin" utility to create your turnuser/turnpass in the database, and to create an administrator user for logging in to the web-admin console.  The commands are prototyped below, the first command will create the admin password and the second will create the normal user.  You can use the same username/password defined in the config file above:

```
turnadmin -A -u << Turn Admin Username >> -p << Turn Admin User Password >> --db /var/turnserver/turndb
turnadmin -a -u << Turn Username >> -p << Turn User Password >> -r << Realm >>
```
