# Networking Notes

## 1. Client and server
A client asks, a server replies.

    Phone (client) --"any new mail?"--> Email server
    Phone (client) <---"here are 3"---- Email server

- Real life: you (client) and a restaurant kitchen (server).
- Server is a role. An app server is also a client to its database.

Commands: `python3 -m http.server 8080`, `curl http://localhost:8080`

## 2. IP address
- Private IP = flat number. Public IP = building's street address.
- Private ranges: `10.x.x.x`, `172.16.x.x` to `172.31.x.x`, `192.168.x.x`

Commands: `ip a`, `curl -4 ifconfig.me`

## 3. Gateway, routing, NAT, DHCP

    Phone --> Router (gateway + NAT) --> ISP --> Internet

| Term | Meaning | Real life |
|---|---|---|
| Gateway | Exit from the local network | Colony main gate |
| Routing | Choosing the path | Parcel sorting centres |
| NAT | Private IP to public IP | Office receptionist |
| DHCP | Gives IPs automatically | Hotel room allotment |

Commands: `ip route`, `traceroute 8.8.8.8`

## 4. Ports
IP finds the machine, port finds the application.

    Server (building)
    |-- :22    SSH
    |-- :80    HTTP
    |-- :443   HTTPS
    |-- :8080  Tomcat (common default)

Commands: `netstat -tulpn`, `nc -zv localhost 8080`

## 5. DNS
Name to IP, like phone contacts.

    Local cache --> Resolver --> Root --> .com --> Authoritative server

| Record | Purpose |
|---|---|
| A | Name to IPv4 |
| AAAA | Name to IPv6 |
| CNAME | Name to another name |
| MX | Mail server for a domain |

TTL = how long an answer can be cached.

Commands: `nslookup google.com`, `cat /etc/resolv.conf`

## 6. TCP vs UDP

| TCP | UDP |
|---|---|
| 3-way handshake (SYN, SYN-ACK, ACK) | No handshake |
| Resends lost data, keeps order | No resend, no ordering |
| SSH, email, most web traffic | Calls, gaming, most DNS lookups |

## 7. HTTP, HTTPS, TLS
- HTTP = postcard. HTTPS = sealed envelope. Certificate = ID card.

| Code | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved permanently |
| 403 | Forbidden |
| 404 | Not found |
| 500 | Server error |
| 502 | Bad gateway |

Commands: `curl -I https://google.com`, `curl -v https://google.com`

## 8. SSH and keys
- Public key = lock (safe to share). Private key = key (never share).
- "Connection refused": check the service. "Timed out": check network path. "Permission denied (publickey)": check user and key.

Commands: `ssh-keygen -t ed25519`, `ssh-copy-id user@server`, `ssh -v user@server`

## 9. CIDR and subnetting

    /24  /25  /26  /27  /28  /29  /30
    256  128   64   32   16    8    4   total
    254  126   62   30   14    6    2   usable

1. Block size = 2^(32 - CIDR)
2. Network = start of the block
3. Broadcast = start + size - 1
4. Usable = everything in between

Example, `192.168.1.64/27`: network .64, usable .65 to .94, broadcast .95

## Pending topics
- [ ] 10. Firewalls (started, not finished)
- [ ] 11. Proxy, load balancer, VPN
- [ ] 12. Troubleshooting
- [ ] 13. OSI model summary
