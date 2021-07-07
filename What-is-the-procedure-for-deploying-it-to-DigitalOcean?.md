Hello,
Let's get wireguard-manager up and running on a digitalocean droplet.

Let's begin by generating the droplet on digitalocean, and then ssh into the droplet
```
ssh root@127.0.0.1 [Replace `root` with the username of your droplet.] [Replace `127.0.0.1` with the IP address of your droplet]
```
Let's download the wireguard-manager file once you've successfully ssh'd into your droplet.
```
curl https://raw.githubusercontent.com/complexorganizations/wireguard-manager/main/wireguard-manager.sh --create-dirs -o /usr/local/bin/wireguard-manager.sh
```
Let's start by making the file executable.
```
chmod +x /usr/local/bin/wireguard-manager.sh
```
Let's execute the file and see what configurations are created.
```
bash /usr/local/bin/wireguard-manager.sh
```