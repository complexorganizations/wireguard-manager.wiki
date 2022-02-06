If you run into the issue where dns is not being resolved, than run this command.
```
sed -i "s|auto-trust-anchor-file: /var/lib/unbound/root.key|# auto-trust-anchor-file: /var/lib/unbound/root.key|" /etc/unbound/unbound.conf
```
than finally restart unbound.
```
service unbound restart
```