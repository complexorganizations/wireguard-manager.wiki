```
curl https://raw.githubusercontent.com/StevenBlack/hosts/master/alternates/fakenews-gambling-porn-social/hosts -o /tmp/hosts
echo "include: /etc/unbound/unbound.conf.d/ads.conf" >>/etc/unbound/unbound.conf
cat /tmp/hosts | grep '^0\.0\.0\.0' | awk '{print "local-zone: \""$2"\" redirect\nlocal-data: \""$2" IN A 0.0.0.0\""}' >/etc/unbound/unbound.conf.d/ads.conf
rm -f /tmp/hosts
systemctl restart unbound
```