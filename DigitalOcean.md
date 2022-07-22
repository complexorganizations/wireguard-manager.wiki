Hello,

Wireguard-manager and DigitalOcean have formed a sponsorship, and they have supplied credits to test WireGuard Manager's new exciting features.
If you'd like to join up for their services, please use the referral link. Give their (great) infrastructure a try if you haven't already. We were already utilizing it prior to the sponsorship.


### Installing WireGuard Manager on DigitalOcean

#### FAQ
What operating system should I use while deploying to DigitalOcean?
- Most current operating systems are already supported, but if you don't have a preference, the newest version of Ubuntu works wonderfully; for a complete list, see README.md.

To deploy it to DigitalOcean, which ports will I need to forward?
- To successfully deploy it to DigitalOcean, either the port of your choose or the default port of `51820` must be forwarded.

Do I need to forward the port for unbound if I'm using it?
- You don't need to forward those ports because all DNS traffic is routed through the VPN.

#### Installation

Let's begin by generating the droplet on DigitalOcean, and then ssh into the droplet
``` bash
$ ssh root@127.0.0.1 # [Replace `root` with the username of your droplet. Replace `127.0.0.1` with the IP address of your droplet]
```
Let's download the wireguard-manager file once you've successfully ssh'd into your droplet.
``` bash
curl https://raw.githubusercontent.com/complexorganizations/wireguard-manager/main/wireguard-manager.sh --create-dirs -o /usr/local/bin/wireguard-manager.sh
```
Let's start by making the file executable.
``` bash
chmod +x /usr/local/bin/wireguard-manager.sh
```
Let's execute the file and see what configurations are created.
``` bash
bash /usr/local/bin/wireguard-manager.sh
```
Alternatively, we may use the headless installer option to make this procedure go faster.
``` bash
bash /usr/local/bin/wireguard-manager.sh --install
```

##### Please go to `README.md` for a comprehensive list of all features and instructions.