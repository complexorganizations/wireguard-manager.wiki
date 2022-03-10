### Enable logging
```
echo -e "\tlogfile: /var/log/unbound.log
\tverbosity: 1
\tlog-queries: yes" >>/etc/unbound/unbound.conf
```
### Create logs files
```
touch /var/log/unbound.log
chown unbound:unbound /var/log/unbound.log
```
### Restart Unbound
```
systemctl restart unbound
```
### Finally view logs
```
tail -f /var/log/unbound.log
```