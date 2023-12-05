### Understanding the Backup Process for WireGuard Manager

The backup process involves creating a duplicate of essential files required to transfer WireGuard Manager from one system to another. This ensures a seamless transition and restoration of settings on a different system.

### Which Files Are Included in the Backup?

The backup specifically includes the following configuration file:

- `/etc/wireguard/wg0.conf`

This file contains the necessary configuration details for WireGuard Manager.

### Backup Storage Location

The backup is stored as a compressed zip file at this location:

- `/var/backups/wireguard-manager.zip`

This file can be accessed and transferred as needed for backup purposes.

### Backup Password Storage

The password for accessing the backup is securely stored in a hidden file within the user's home directory:

- `${HOME}/.wireguard-manager`

This approach ensures that the password is kept safe and separate from the backup file.

### Restoring From Backup

To restore WireGuard Manager using the backup, move or access the backup file located at:

- `/var/backups/wireguard-manager.zip`

This file should be placed in an appropriate location on the new system for the restoration process.