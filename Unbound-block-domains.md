```
echo "include: /etc/unbound/unbound.conf.d/host.conf" >>/etc/unbound/unbound.conf
curl "https://raw.githubusercontent.com/complexorganizations/unbound-manager/main/configs/host" -o /tmp/host
sed -i -e "s_.*_0.0.0.0 &_" /tmp/host
grep "^0\.0\.0\.0" "/tmp/host" | awk '{print "local-data: \""$2" IN A 0.0.0.0\""}' >"/etc/unbound/unbound.conf.d/host.conf"
rm -f /tmp/host
```