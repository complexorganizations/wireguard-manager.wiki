```
curl https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts -o /tmp/hosts
echo "include: /etc/unbound/unbound.conf.d/block-list.conf" >>/etc/unbound/unbound.conf
cat /tmp/hosts | grep '^0\.0\.0\.0' | awk '{print "local-zone: \""$2"\" redirect\nlocal-data: \""$2" IN A 0.0.0.0\""}' >/etc/unbound/unbound.conf.d/block-list.conf
rm -f /tmp/hosts
systemctl restart unbound
```