### Block domains using unbound.
``` bash
echo -e "/tinclude: /etc/unbound/unbound.conf.d/hosts.conf" >>/etc/unbound/unbound.conf
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/assets/hosts" | awk '{print "local-zone: \""$1"\" always_refuse"}' >/etc/unbound/unbound.conf.d/hosts.conf
systemctl restart unbound
service unbound restart
```

### Unbound, enable logging.
``` bash
sed -i "s|verbosity: 0|verbosity: 5|" /etc/unbound/unbound.conf
echo -e "\tlogfile: /var/log/unbound.log
\tlog-queries: yes" >>/etc/unbound/unbound.conf
touch /var/log/unbound.log
chown unbound:unbound /var/log/unbound.log
systemctl restart unbound
service unbound restart
tail -f /var/log/unbound.log
```

### Unbound not resolving domains.
``` bash
sed -i "s|auto-trust-anchor-file: /var/lib/unbound/root.key|# auto-trust-anchor-file: /var/lib/unbound/root.key|" /etc/unbound/unbound.conf
systemctl restart unbound
service unbound restart
```