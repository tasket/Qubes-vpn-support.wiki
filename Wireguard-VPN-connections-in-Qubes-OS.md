A preliminary attempt at connecting a Qubes R4.0 system via Wireguard VPN tunneling protocol using Mullvad.net as an example. This method only worked for a brief time while Qubes 4 beta was transitioning between VM technologies, so I'm leaving this page here only as an archive.

Currently I recommend creating a Standalone VM from a Debian 9 template (this is most easily done from the Create VM GUI) with `provides network` selected, set it to HVM mode and `kernel` pref set to blank '', and then install the `wireguard` package (currently in `unstable` repo). From there you can use `wg` directly or try out the wireguard example conf supplied with Qubes-vpn-support or [qubes-tunnel](https://github.com/tasket/qubes-tunnel).

---
---

## Installation on Debian 9


Note: Debian templates are currently compiled on Fedora and this prevents Wireguard's DKMS installation from working (gcc versions don't match). Therefore a fedora-25 template will be used for the first steps to retrieve a compatible binary.

1. Make the kernel modules folder writable.

In a fedora-25 based appVM[1], open a CLI/terminal and type:
```
sudo su -
mkdir /newmodules
cp -a /lib/modules/$(uname -r) /newmodules
mount --bind /newmodules/$(uname -r) /lib/modules/$(uname -r)
```

2. Install Wireguard.
```
dnf copr enable jdoss/wireguard
dnf install wireguard-dkms wireguard-tools
```

3. Copy the Wireguard module to a Debian-based appVM named 'vpn'.

```
qvm-copy-to-vm vpn /lib/modules/$(uname -r)/extra/wireguard.ko
```

4. Switch to the debian-9 template and type:
```
sudo su -
echo "deb http://deb.debian.org/debian/ unstable main" > /etc/apt/sources.list.d/unstable-wireguard.list
printf 'Package: *\nPin: release a=unstable\nPin-Priority: 150\n' > /etc/apt/preferences.d/limit-unstable
apt update
apt install wireguard-tools
```

Then shutdown the template.

5. Since module folders are read-only, load required modules from /rw/config using a script.

In the vpn appVM run[1]:
```
cp QubesIncoming/sourcevmname/wireguard.ko /rw/config
```

Next add to /rw/config/rc.local:
```
modprobe udp_tunnel
modprobe ip6_udp_tunnel
insmod /rw/config/wireguard.ko
```

Then make it executable with `chmod +x /rw/config/rc.local` and run it with `/rw/config/rc.local`.

6. Re-start the vpn VM.

Firewall Anti-leak & DNS Setup
---
Add the following to `/rw/config/qubes-ip-change-hook`
```
#!/bin/sh
. /var/run/qubes/qubes-ns
vpndns1=193.138.219.228 # The Mullvad dns for wg, only one?
iptables -F OUTPUT
iptables -I FORWARD -o eth0 -j DROP
iptables -I FORWARD -i eth0 -j DROP
iptables -F PR-QBS -t nat
iptables -A PR-QBS -t nat -d $NS1 -p udp --dport 53 -j DNAT --to $vpndns1
iptables -A PR-QBS -t nat -d $NS1 -p tcp --dport 53 -j DNAT --to $vpndns1
iptables -A PR-QBS -t nat -d $NS2 -p udp --dport 53 -j DNAT --to $vpndns1
iptables -A PR-QBS -t nat -d $NS2 -p tcp --dport 53 -j DNAT --to $vpndns1
```

...then make it executable with `chmod +x` but do not run it yet!

Setup Wireguard connection and activate
---

1. Fetch the Mullvad wg [connection script](https://mullvad.net/guides/wireguard-and-mullvad-vpn/):
```
curl -LO https://mullvad.net/media/files/mullvad-wg.sh && chmod +x ./mullvad-wg.sh
```

2. Run firewall then mullvad scripts.
```
sudo /rw/config/qubes-ip-change-hook
./mullvad-wg.sh
wg-quick up mullvad-se1 # Change se1 to us1 or other suitable location ID
```

See linked [Mullvad howto](https://mullvad.net/guides/wireguard-and-mullvad-vpn/) page for additional details.

NOTES
---
1. If using a vpn VM based on Fedora instead, perform steps 1 & 2 in a Fedora 25 template, skip steps 3 & 4 and use this `cp` command at the start of step 5: `cp /lib/modules/extra/wireguard.ko /rw/config`.
