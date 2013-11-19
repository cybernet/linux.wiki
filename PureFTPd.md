### How to install **PureFTPd** ###

iNstall RPMForge repo **&&** get the latest version of Pure FTPd


```
#!bash

rpm -Uvh http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm **&&** yum install pure-ftpd -y
```


# Create a firewall entry

```
#!bash

iptables -I INPUT -m tcp -p tcp --dport 20:21 -j ACCEPT
```

# Configure Pure FTPd

```
#!bash

cd /etc/pure-ftpd && wget -N https://raw.github.com/cybernet/linux/centos/etc/pure-ftpd/pure-ftpd.conf && touch pureftpd.pdb
```

```
#!bash

chkconfig pure-ftpd on
```