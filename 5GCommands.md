# 5G Open5GS - Commands & Troubleshooting Guide

---

## 1. System Information & Status

Check basic system health and status.

| Command | Description |
|---------|-------------|
| `hostname` | Show server hostname |
| `uptime` | Show system uptime and load |
| `free -h` | Display memory usage |
| `df -h` | Show disk space usage |
| `ip addr show` | Display all network interfaces |
| `systemctl status mongod` | Check MongoDB status |

---

## 2. Open5GS Services

### Service Status & Management

| Command | Description |
|---------|-------------|
| `systemctl status open5gs-amfd` | AMF - Access and Mobility Management Function |
| `systemctl status open5gs-smfd` | SMF - Session Management Function |
| `systemctl status open5gs-upfd` | UPF - User Plane Function |
| `systemctl status open5gs-nrfd` | NRF - Network Repository Function |
| `systemctl status open5gs-ausfd` | AUSF - Authentication Server Function |
| `systemctl status open5gs-udmd` | UDM - Unified Data Management |
| `systemctl status open5gs-udrd` | UDR - Unified Data Repository |
| `systemctl status open5gs-pcfd` | PCF - Policy Control Function |
| `systemctl status open5gs-nssfd` | NSSF - Network Slice Selection Function |
| `systemctl status open5gs-bsfd` | BSF - Binding Support Function |

### Service Restart

```bash
# Restart single service (AMF)
sudo systemctl restart open5gs-amfd

# Restart ALL Open5GS services
for svc in amfd smfd upfd nrfd ausfd udmd udrd pcfd nssfd bsfd; do sudo systemctl restart open5gs-$svc; done
```

---

## 3. Configuration Files

View and manage Open5GS configuration.

| Command | Description |
|---------|-------------|
| `cat /etc/open5gs/amf.yaml` | View AMF config (PLMN, TAC, NGAP) |
| `cat /etc/open5gs/smf.yaml` | View SMF config (UE IP pool, DNS) |
| `cat /etc/open5gs/upf.yaml` | View UPF config (GTP-U, subnet) |
| `ls -la /etc/open5gs/` | List all config files |
| `sudo nano /etc/open5gs/amf.yaml` | Edit AMF configuration |

---

## 4. UERANSIM (gNB & UE Simulator)

### gNB (5G Base Station) & UE (User Equipment)

```bash
# Start gNB (5G Base Station)
cd ~/UERANSIM && ./build/nr-gnb -c config/open5gs-gnb.yaml

# Start UE (requires sudo for TUN)
cd ~/UERANSIM && sudo ./build/nr-ue -c config/open5gs-ue.yaml
```

### UERANSIM Configuration

| Command | Description |
|---------|-------------|
| `cat ~/UERANSIM/config/open5gs-gnb.yaml` | View gNB configuration |
| `cat ~/UERANSIM/config/open5gs-ue.yaml` | View UE config (IMSI, Key, OPc) |

### UERANSIM Status & Control

| Command | Description |
|---------|-------------|
| `./build/nr-cli gnb1 -e status` | Check gNB status via CLI |
| `./build/nr-cli imsi-999700000000001 -e status` | Check UE status |
| `ps aux \| grep nr-` | Check running UERANSIM processes |
| `sudo pkill nr-gnb && sudo pkill nr-ue` | Stop all UERANSIM processes |

---

## 5. Network Testing

Test connectivity via 5G network interface.

| Command | Description |
|---------|-------------|
| `ip addr show uesimtun0` | Check UE tunnel interface |
| `ping -I uesimtun0 8.8.8.8 -c 4` | Ping via 5G network |
| `ping -I uesimtun0 google.com -c 4` | Test DNS resolution via 5G |
| `curl --interface uesimtun0 https://ifconfig.me` | Check public IP via 5G |
| `traceroute -i uesimtun0 8.8.8.8` | Trace route via 5G |
| `ip route show table all \| grep uesimtun` | Check UE routing table |

---

## 6. Logs & Monitoring

Monitor Open5GS service logs in real-time.

```bash
# Follow AMF logs (live)
journalctl -u open5gs-amfd -f

# Follow SMF logs (live)
journalctl -u open5gs-smfd -f

# Follow UPF logs (live)
journalctl -u open5gs-upfd -f
```

| Command | Description |
|---------|-------------|
| `journalctl -u open5gs-amfd --since "1 hour ago"` | AMF logs from last hour |
| `tail -f /var/log/open5gs/*.log` | Follow all log files |
| `grep -i error /var/log/open5gs/*.log` | Find errors in logs |

---

## 7. Packet Capture & Protocol Analysis

Capture and analyze 5G network traffic.

```bash
# Capture SCTP (N2/NGAP control plane)
sudo tcpdump -i any sctp -w /tmp/sctp.pcap

# Capture GTP-U (N3 user plane)
sudo tcpdump -i any port 2152 -w /tmp/gtpu.pcap

# Capture UPF tunnel traffic
sudo tcpdump -i ogstun -w /tmp/ogstun.pcap

# Live decode NGAP protocol
tshark -i any -f sctp -Y ngap
```

### Network Port & Connection Info

| Command | Description |
|---------|-------------|
| `ss -tlnp \| grep open5gs` | Show Open5GS listening ports |
| `ss -anp \| grep sctp` | Show SCTP connections |

---

## 8. MongoDB & Subscriber Management

Manage subscriber database in MongoDB.

```bash
# Connect to Open5GS MongoDB
mongosh open5gs

# List all subscribers (in MongoDB shell)
db.subscribers.find().pretty()

# Count total subscribers (in MongoDB shell)
db.subscribers.countDocuments()
```

---

## 9. NAT & Routing Configuration

Configure network address translation and routing.

| Command | Description |
|---------|-------------|
| `sudo sysctl net.ipv4.ip_forward` | Check IP forwarding status |
| `sudo sysctl -w net.ipv4.ip_forward=1` | Enable IP forwarding |
| `sudo iptables -t nat -L -n -v` | Show NAT rules |
| `ip route` | Show routing table |

### NAT Masquerade Setup

```bash
# Add NAT masquerade for UE traffic (10.45.0.0/16)
sudo iptables -t nat -A POSTROUTING -s 10.45.0.0/16 ! -o ogstun -j MASQUERADE
```

---

## 10. Troubleshooting & Recovery

Emergency fixes and kernel diagnostics.

| Command | Description |
|---------|-------------|
| `sudo pkill -9 nr-gnb; sudo pkill -9 nr-ue` | Force kill UERANSIM processes |
| `sudo ip link delete uesimtun0` | Remove stale UE tunnel interface |
| `dmesg \| tail -50` | Check last 50 kernel messages |
| `sudo systemctl daemon-reload` | Reload systemd configuration |

---

## Quick Reference - Common Workflows

### Start Complete 5G Network
```bash
# Terminal 1: Start all Open5GS services
for svc in amfd smfd upfd nrfd ausfd udmd udrd pcfd nssfd bsfd; do sudo systemctl restart open5gs-$svc; done

# Terminal 2: Start gNB
cd ~/UERANSIM && ./build/nr-gnb -c config/open5gs-gnb.yaml

# Terminal 3: Start UE
cd ~/UERANSIM && sudo ./build/nr-ue -c config/open5gs-ue.yaml

# Terminal 4: Monitor
journalctl -u open5gs-amfd -f
```

### Test 5G Connectivity
```bash
ping -I uesimtun0 8.8.8.8 -c 4
curl --interface uesimtun0 https://ifconfig.me
```

### Debug Issues
```bash
ps aux | grep open5gs          # Check running services
journalctl -u open5gs-amfd -f  # Monitor AMF logs
ss -tlnp | grep open5gs        # Check ports
```

---

