### How does the backup work?
The backup works by, creating a copy of all the files that are necessary to move WireGuard manager from one system to another.


### What files do the backup copy?
```
/etc/wireguard/wg0.conf
```


### Where is the backup stored?
```
/var/backups/wireguard-manager.zip
```


### Where is the backup password stored?
It stores the password in `${HOME}/.wireguard-manager`


### Where do I move the backup file to restore?
```
/var/backups/wireguard-manager.zip
```