# Port Redirection
Transparent Server Access Redirection Using Port Forwarding (DNAT)
Computer Networks Lab – Group Project

## IP Plan
| Machine       | IP              | Role                              |
|---------------|-----------------|-----------------------------------|
| Client        | 192.168.56.5    | User / attacker                   |
| Gateway       | 192.168.56.10   | Runs iptables redirection + GUI   |
| Dummy Server  | 192.168.56.20   | Fake server (SSH + web page)      |

## Team and Folders
| Member   | Name        | Role                              | Folder               |
|----------|-------------|-----------------------------------|----------------------|
| Member 1 | Haris       | Lab and Network Infrastructure    | 1-network-setup/     |
| Member 2 | Anas        | Gateway and Port Forwarding (NAT) | 2-gateway-nat/       |
| Member 3 | Muhammad    | Real and Dummy Servers            | 3-servers/           |
| Member 4 | Hammad      | Testing and Packet Capture        | 4-testing-captures/  |
| Member 5 | Khushbakht  | Front-End GUI                     | 5-gui/               |

## Team Rules
1. Always `git pull` before you start working.
2. Only edit files inside your own folder.
3. Commit with clear messages, then `git push`.
