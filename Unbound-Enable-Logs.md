### Enable logging
```
echo -e "\tlogfile: /var/log/unbound.log
\tlog-queries: yes" >>/etc/unbound/unbound.conf
```
### Create logs files
```
touch /var/log/unbound.log
chown root:root /var/log/unbound.log
```
### Restart Unbound
```
systemctl restart unbound
```
### Finally view logs
```
tail -f /var/log/unbound.log
```