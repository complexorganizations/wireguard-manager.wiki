## Installing the lists

#### Advertisement
```
echo "include: /etc/unbound/unbound.conf.d/advertisement.conf" >>/etc/unbound/unbound.conf
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/configs/advertisement" -o /tmp/advertisement
sed -i -e "s_.*_0.0.0.0 &_" /tmp/advertisement
grep "^0\.0\.0\.0" "/tmp/advertisement" | awk '{print "local-data: \""$2" IN A 0.0.0.0\""}' >"/etc/unbound/unbound.conf.d/advertisement.conf"
rm -f /tmp/advertisement
```

#### Malicious
```
echo "include: /etc/unbound/unbound.conf.d/malicious.conf" >>/etc/unbound/unbound.conf
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/configs/malicious" -o /tmp/malicious
sed -i -e "s_.*_0.0.0.0 &_" /tmp/malicious
grep "^0\.0\.0\.0" "/tmp/malicious" | awk '{print "local-data: \""$2" IN A 0.0.0.0\""}' >"/etc/unbound/unbound.conf.d/malicious.conf"
rm -f /tmp/malicious
```

#### Social-Engineering
```
echo "include: /etc/unbound/unbound.conf.d/social-engineering.conf" >>/etc/unbound/unbound.conf
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/configs/social-engineering" -o /tmp/social-engineering
sed -i -e "s_.*_0.0.0.0 &_" /tmp/social-engineering
grep "^0\.0\.0\.0" "/tmp/social-engineering" | awk '{print "local-data: \""$2" IN A 0.0.0.0\""}' >"/etc/unbound/unbound.conf.d/social-engineering.conf"
rm -f /tmp/social-engineering
```

#### Explicit
```
echo "include: /etc/unbound/unbound.conf.d/explicit.conf" >>/etc/unbound/unbound.conf
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/configs/explicit" -o /tmp/explicit
sed -i -e "s_.*_0.0.0.0 &_" /tmp/explicit
grep "^0\.0\.0\.0" "/tmp/explicit" | awk '{print "local-data: \""$2" IN A 0.0.0.0\""}' >"/etc/unbound/unbound.conf.d/explicit.conf"
rm -f /tmp/explicit
```

---

## Updating the lists

#### Advertisement
```
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/configs/advertisement" -o /tmp/advertisement
sed -i -e "s_.*_0.0.0.0 &_" /tmp/advertisement
rm -f /etc/unbound/unbound.conf.d/advertisement.conf
grep "^0\.0\.0\.0" "/tmp/advertisement" | awk '{print "local-data: \""$2" IN A 0.0.0.0\""}' >"/etc/unbound/unbound.conf.d/advertisement.conf"
rm -f /tmp/advertisement
```

#### Malicious
```
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/configs/malicious" -o /tmp/malicious
sed -i -e "s_.*_0.0.0.0 &_" /tmp/malicious
rm -f /etc/unbound/unbound.conf.d/malicious.conf
grep "^0\.0\.0\.0" "/tmp/malicious" | awk '{print "local-data: \""$2" IN A 0.0.0.0\""}' >"/etc/unbound/unbound.conf.d/malicious.conf"
rm -f /tmp/malicious
```

#### Social-Engineering
```
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/configs/social-engineering" -o /tmp/social-engineering
sed -i -e "s_.*_0.0.0.0 &_" /tmp/social-engineering
rm -f /etc/unbound/unbound.conf.d/social-engineering.conf
grep "^0\.0\.0\.0" "/tmp/social-engineering" | awk '{print "local-data: \""$2" IN A 0.0.0.0\""}' >"/etc/unbound/unbound.conf.d/social-engineering.conf"
rm -f /tmp/social-engineering
```

#### Explicit
```
curl "https://raw.githubusercontent.com/complexorganizations/content-blocker/main/configs/explicit" -o /tmp/explicit
sed -i -e "s_.*_0.0.0.0 &_" /tmp/explicit
rm -f /etc/unbound/unbound.conf.d/explicit.conf
grep "^0\.0\.0\.0" "/tmp/explicit" | awk '{print "local-data: \""$2" IN A 0.0.0.0\""}' >"/etc/unbound/unbound.conf.d/explicit.conf"
rm -f /tmp/explicit
```

## Last but not least, remember to restart unbound.
```
systemctl restart unbound
service unbound restart
```