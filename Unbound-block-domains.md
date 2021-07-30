## Installing the lists

#### Hosts
```
echo "include: /etc/unbound/unbound.conf.d/hosts.conf" >>/etc/unbound/unbound.conf
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/assets/hosts" -o /tmp/hosts
awk '$1' /tmp/hosts | awk '{print "local-zone: \""$1"\" redirect\nlocal-data: \""$1" IN A 0.0.0.0\""}' >>/etc/unbound/unbound.conf.d/hosts.conf
rm -f /tmp/hosts
```

---

## Updating the lists

#### Hosts
```
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/assets/hosts" -o /tmp/hosts
awk '$1' /tmp/hosts | awk '{print "local-zone: \""$1"\" redirect\nlocal-data: \""$1" IN A 0.0.0.0\""}' >>/etc/unbound/unbound.conf.d/hosts.conf
rm -f /tmp/hosts
```

## Last but not least, remember to restart unbound.
```
systemctl restart unbound
service unbound restart
```