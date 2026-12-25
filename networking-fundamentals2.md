# Networking Notes: Topics 10 to 13

Continues from the notes for topics 1 to 9.

## 10. Firewalls
A security guard that allows or blocks traffic by source, destination, port and protocol.

    Visitor --> [Firewall] --> Server
                 22  : your IP only
                 80  : everyone
                 443 : everyone
                 3306: app server only

| Action | What you see |
|---|---|
| Allow | Connects, if the app is listening |
| Deny (drop) | Timeout |
| Reject | Connection refused |

    sudo ufw allow 22/tcp    # allow SSH before enabling
    sudo ufw allow 80/tcp
    sudo ufw enable
    sudo ufw status

## 11. Proxy, load balancer, VPN
| Term | Job | Real life |
|---|---|---|
| Forward proxy | Acts for clients | Assistant buying for you |
| Reverse proxy | Acts for servers | Receptionist |
| Load balancer | Shares requests | Bank token system |
| VPN | Encrypted tunnel to a private network | Private tunnel to office |

    Users --> Load balancer --> App 1 / App 2 / App 3

- Health check: is the server up?
- Failover: traffic goes to healthy servers.
- Auto scaling: adds or removes servers based on load.

## 12. Troubleshooting

    ip a                        # my IP
    ip route                    # my gateway
    ping <server>               # reachable? (may be blocked)
    nslookup <domain>           # DNS
    nc -zv -w 5 <server> 443    # port
    curl -I https://<domain>    # reply

| Symptom | Look first at |
|---|---|
| Name not resolved | DNS |
| Timeout | Firewall or route |
| Connection refused | Service or port |
| 4xx | The request or access rights |
| 500 | Application logs |
| 502 | App behind the proxy |

### 502 with Nginx (app on 8080)

    sudo tail -n 50 /var/log/nginx/error.log
    netstat -tulpn
    curl -I http://localhost:8080
    grep -r proxy_pass /etc/nginx/

## 13. OSI model
| Layer | Name | Example |
|---|---|---|
| 7 | Application | HTTP, DNS, SSH |
| 6 | Presentation | Encryption, data format |
| 5 | Session | Keeping a conversation open |
| 4 | Transport | TCP, UDP, ports |
| 3 | Network | IP, routing |
| 2 | Data Link | MAC, switch |
| 1 | Physical | Cable, Wi-Fi signal |

Memory (7 to 1): All People Seem To Need Data Processing.

## Interview: what happens when you open https://google.com?
1. DNS resolves the name to an IP.
2. Packets go through the gateway (NAT) and ISP to the server.
3. TCP 3-way handshake on port 443.
4. TLS checks the certificate and sets up encryption.
5. Browser sends an HTTP GET request.
6. Server replies 200 OK with HTML.
7. Browser loads CSS, JavaScript and images, then shows the page.

With HTTP/3, QUIC over UDP replaces steps 3 and 4.
