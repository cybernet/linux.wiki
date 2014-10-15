### How to install **PureFTPd**

> Install RPMForge repo **&&** get the latest version of Pure-FTPd

```sh
rpm -Uvh http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm **&&** yum install pure-ftpd -y
```
# Create a firewall entry

```sh
iptables -I INPUT -m tcp -p tcp --dport 20:21 -j ACCEPT
```

# Configure Pure FTPd

```sh
cd /etc/pure-ftpd && wget -N https://raw.githubusercontent.com/cybernet/linux/centos/etc/pure-ftpd/pure-ftpd.conf && touch pureftpd.pdb
```

```sh
chkconfig pure-ftpd on
```