# Moltbot Safe Testing Guide

## Overview

This setup provides a **security-hardened Docker environment** for testing Moltbot (formerly Clawdbot) with minimal risk to your system.

---

## Security Measures Implemented

### 1. **Process Isolation**
- **What**: Container runs as non-root user (UID 1000)
- **Why**: Prevents the container from having root privileges even if compromised
- **Protection**: Limits damage if malicious code executes

### 2. **Filesystem Restrictions**
- **What**: Read-only root filesystem + isolated volume mounts
- **Why**: Container cannot modify its own system files
- **Protection**: Prevents persistent backdoors or system modifications
- **Volumes**: Only `./moltbot-data` and `./moltbot-config` are accessible

### 3. **Capability Dropping**
- **What**: All Linux capabilities dropped (`cap_drop: ALL`)
- **Why**: Removes powerful system privileges (network admin, sys admin, etc.)
- **Protection**: Prevents privilege escalation attacks

### 4. **Resource Limits**
- **What**: CPU limited to 2 cores, RAM to 2GB
- **Why**: Prevents resource exhaustion attacks
- **Protection**: Container can't freeze your system by consuming all resources

### 5. **Version Pinning**
- **What**: Uses specific version tag (`2026.1.24-1`), not `latest`
- **Why**: Allows verification of exact code you're running
- **Protection**: Prevents automatic pull of potentially compromised updates

### 6. **No Privilege Escalation**
- **What**: `no-new-privileges` security option
- **Why**: Prevents processes from gaining more privileges than parent
- **Protection**: Blocks elevation of privilege attacks

### 7. **Network Isolation (Optional)**
- **What**: Can set `internal: true` to block all internet access
- **Why**: Prevents data exfiltration
- **Protection**: Nothing can leave your machine

---

## Before You Run - Verification Checklist

### Step 1: Verify Image Integrity

```bash
# Pull the image first
docker pull ghcr.io/moltbot/clawdbot:2026.1.24-1

# Check the image digest and metadata
docker inspect ghcr.io/moltbot/clawdbot:2026.1.24-1

# Look for:
# - Created date (should match official release date)
# - Size (compare with official documentation)
# - Labels and author information
```

### Step 2: Check for Recent Security Issues

Before running, check:
- GitHub issues: https://github.com/moltbot/moltbot/issues
- Look for terms: "security", "vulnerability", "compromised", "malware"
- Check latest commits for suspicious activity

### Step 3: Review Configuration Files

```bash
# Review docker-compose.yml
cat docker-compose.yml

# Review .env file
cat .env

# Ensure no unexpected volumes or privileged settings
```

---

## Running the Container Safely

### Initial Start

```bash
# Create isolated directories
mkdir -p moltbot-data moltbot-config

# Start in foreground first (easier to monitor)
docker-compose up

# Watch the logs carefully for:
# - Unexpected network connections
# - File access attempts outside /data and /config
# - Suspicious error messages
# - Cryptocurrency mining indicators (high CPU usage)
```

### What Normal Behavior Looks Like

✅ **Expected**:
- Initializing configuration files
- Loading AI models or connecting to APIs
- Listening on specified ports
- Reading/writing to /data and /config directories

❌ **RED FLAGS**:
- Attempting to access files outside mounted volumes
- Unexpected outbound network connections
- Trying to install additional packages
- Cryptocurrency addresses in logs
- Port scanning activity
- Requests for sudo or root access

---

## Monitoring the Container

### Real-time Log Monitoring

```bash
# Watch logs in real-time
docker-compose logs -f

# Check for specific patterns
docker-compose logs | grep -i "error\|warning\|fail"

# Monitor network activity
docker-compose logs | grep -i "http\|connection\|network"
```

### Resource Monitoring

```bash
# Check CPU and memory usage
docker stats moltbot-test

# Should stay within limits (2 CPU cores, 2GB RAM)
# Sustained high usage without explanation is suspicious
```

### File System Monitoring

```bash
# Check what files were created
ls -la moltbot-data/
ls -la moltbot-config/

# Look for:
# - Unexpected executables
# - Large files (could be data exfiltration)
# - Hidden files (.hidden-file)
# - Suspicious file names
```

### Network Monitoring

```bash
# Check active network connections
docker exec moltbot-test netstat -tuln

# Or from host
lsof -i -n -P | grep moltbot
```

---

## Emergency Stop Procedures

### If You See Suspicious Activity

```bash
# Immediately stop the container
docker-compose down

# Remove the container and volumes
docker-compose down -v

# Remove the image
docker rmi ghcr.io/moltbot/clawdbot:2026.1.24-1

# Inspect what was created
ls -la moltbot-data/
ls -la moltbot-config/

# Check for persistence mechanisms
# Look for cron jobs, systemd services, startup scripts
crontab -l
launchctl list | grep -i molt
```

### Complete Cleanup

```bash
# Stop and remove everything
docker-compose down -v

# Remove directories
rm -rf moltbot-data moltbot-config

# Remove images
docker rmi $(docker images | grep moltbot | awk '{print $3}')

# Verify nothing is running
docker ps -a | grep moltbot
```

---

## Additional Hardening Options

### Option 1: Block All Internet Access

Edit `docker-compose.yml`:
```yaml
networks:
  moltbot-net:
    internal: true  # Change from false to true
```

**Effect**: Container cannot make ANY external connections
**Trade-off**: May break functionality that requires internet

### Option 2: AppArmor/SELinux Profile

If your system supports it:
```yaml
security_opt:
  - apparmor:docker-default
  - seccomp:/path/to/seccomp-profile.json
```

### Option 3: Run in a VM

For maximum isolation:
1. Create a fresh VM (VirtualBox, VMware, UTM)
2. Install Docker in the VM
3. Run the container inside the VM
4. Take a snapshot before running
5. Restore snapshot if anything goes wrong

### Option 4: Network Traffic Inspection

```bash
# Capture all traffic from container
tcpdump -i any -w moltbot-traffic.pcap \
  "src $(docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' moltbot-test)"

# Analyze with Wireshark later
wireshark moltbot-traffic.pcap
```

---

## Known Risks (Current Status)

### Recent Security Incidents

1. **Trademark Dispute** (January 2026)
   - Forced rename from Clawdbot to Moltbot
   - May indicate legal/organizational instability

2. **GitHub Account Hijacking** (January 27, 2026)
   - Founder's account compromised by crypto scammers
   - **Risk**: Malicious code may have been pushed
   - **Mitigation**: Using specific version tag, not latest

### Trust Considerations

- Project underwent sudden rebrand
- Recent security breach of founder's account
- Verify each release independently
- Don't assume future releases are safe

---

## Ongoing Safety Practices

### Daily Checks (If Running Continuously)

```bash
# Check for image updates
docker pull ghcr.io/moltbot/clawdbot:2026.1.24-1

# Compare digests - should NOT change for pinned version
docker images --digests | grep moltbot

# Review logs for anomalies
docker-compose logs --tail=100
```

### Weekly Reviews

- Check GitHub for new security issues
- Review all files in moltbot-data/
- Check system logs for unusual activity
- Verify container resource usage trends

### Before Trusting It

1. Run for at least 1-2 weeks in this isolated setup
2. Monitor continuously during this period
3. Review all created files and network activity
4. Search for independent security audits
5. Check if any security researchers have reviewed it

---

## Testing Checklist

- [ ] Verified image digest matches official release
- [ ] Checked GitHub for recent security issues
- [ ] Reviewed docker-compose.yml and .env
- [ ] Created isolated directories (moltbot-data, moltbot-config)
- [ ] Started container in foreground mode first
- [ ] Monitored logs for 15-30 minutes
- [ ] Checked resource usage (docker stats)
- [ ] Reviewed created files in mounted volumes
- [ ] Tested stop/start procedures
- [ ] Documented any suspicious behavior

---

## When to STOP Testing and Remove

**Stop immediately if**:
- Unexpected outbound connections to unknown IPs
- Attempts to access files outside mounted volumes
- Cryptocurrency mining activity
- Port scanning or network probing
- New processes spawning outside container
- Unauthorized sudo/root access attempts
- Data exfiltration indicators (large uploads)

---

## Questions to Ask Yourself

1. **Does Moltbot need internet access for your test?**
   - If no → set `internal: true` in networks

2. **Do you need persistent data?**
   - If no → use `-v` flag with `docker-compose down` to remove volumes

3. **Are you comfortable with the recent security incidents?**
   - Consider waiting for independent security audit
   - Use a disposable VM for testing

4. **What's your risk tolerance?**
   - Low → Wait for community vetting
   - Medium → Use this hardened setup with monitoring
   - High → Run in isolated VM with network capture

---

## Additional Resources

- Official Documentation: https://docs.molt.bot
- GitHub Repository: https://github.com/moltbot/moltbot
- Package Registry: https://github.com/moltbot/moltbot/pkgs/container/clawdbot
- Security Issues: https://github.com/moltbot/moltbot/issues?q=is%3Aissue+security

---

## Summary

This setup provides **defense in depth**:
- ✅ Process isolation (Docker containers)
- ✅ User privilege restrictions (non-root)
- ✅ Filesystem isolation (read-only + limited mounts)
- ✅ Capability restrictions (dropped ALL)
- ✅ Resource limits (CPU/RAM caps)
- ✅ Version pinning (no auto-updates)
- ✅ Network controls (optional internet blocking)

**No security measure is perfect**, but these layers significantly reduce risk compared to running directly on your system.

**Remember**: Stay vigilant, monitor actively, and trust but verify.
