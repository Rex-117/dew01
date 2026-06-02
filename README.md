# config-reseau-proxmox.md

### Active le forwarding IP et configure le NAT sur Proxmox

```bash
echo 'net.ipv4.ip_forward=1' >> /etc/sysctl.conf
  sysctl -p
  iptables -t nat -A POSTROUTING -s 10.10.XX.0/24 -o vmbr0 -j MASQUERADE
  apt install iptables-persistent -y
  netfilter-persistent save
```

## Mon numéro XX, les adresses de tes deux bridges, et la commande NAT utilisée

# ![](/config-reseau.png)

## Mission 3 — Première VM créée

# ![](/premier%20VM.png)
