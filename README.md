# Safe Moltbot Testing Environment

A security-hardened Docker setup for safely testing Moltbot (formerly Clawdbot).

## Quick Start

### 1. Review Security Measures
```bash
cat SAFETY_GUIDE.md
```
**Please read this first** - it explains all security measures and what to watch for.

### 2. Verify Image Before Running
```bash
# Pull the specific version
docker pull ghcr.io/moltbot/clawdbot:2026.1.24-1

# Inspect it
docker inspect ghcr.io/moltbot/clawdbot:2026.1.24-1
```

### 3. Check for Recent Security Issues
Visit: https://github.com/moltbot/moltbot/issues

Search for: "security", "vulnerability", "compromised"

### 4. Review Configuration
```bash
# Check docker-compose.yml
cat docker-compose.yml

# Check environment variables
cat .env
```

### 5. Start in Foreground (Recommended First Time)
```bash
# This lets you see logs in real-time
docker-compose up
```

Watch for suspicious activity (see SAFETY_GUIDE.md for red flags)

### 6. Stop When Done
```bash
# Stop the container
docker-compose down

# Or remove everything including data
docker-compose down -v
```

## Files Created

- `docker-compose.yml` - Container configuration with security restrictions
- `.env` - Environment variables and version pinning
- `SAFETY_GUIDE.md` - **Comprehensive security documentation** (READ THIS)
- `README.md` - This file

## Security Features

✅ Runs as non-root user
✅ Read-only filesystem
✅ Isolated volume mounts
✅ All capabilities dropped
✅ Resource limits enforced
✅ No privilege escalation
✅ Version pinned (no auto-updates)
✅ Optional network isolation

## Directory Structure

```
experiment/
├── docker-compose.yml          # Container configuration
├── .env                        # Environment variables
├── SAFETY_GUIDE.md            # Security documentation
├── README.md                  # This file
├── moltbot-data/              # Created on first run (persistent data)
└── moltbot-config/            # Created on first run (configuration)
```

## Important Notes

⚠️ **Recent Security Concerns**:
- Project was forcibly renamed (Clawdbot → Moltbot) in Jan 2026
- Founder's GitHub account was hijacked by crypto scammers on Jan 27, 2026
- **Use caution** and verify each release independently

⚠️ **This setup does NOT guarantee complete safety**:
- It significantly reduces risk through isolation
- You should still monitor activity closely
- For maximum safety, run in a disposable VM

## Monitoring Commands

```bash
# Watch logs
docker-compose logs -f

# Check resource usage
docker stats moltbot-test

# See created files
ls -la moltbot-data/
ls -la moltbot-config/
```

## Emergency Stop

```bash
# Stop immediately
docker-compose down

# Remove everything
docker-compose down -v
rm -rf moltbot-data moltbot-config
docker rmi ghcr.io/moltbot/clawdbot:2026.1.24-1
```

## Next Steps

1. ✅ Read `SAFETY_GUIDE.md` thoroughly
2. ✅ Verify the Docker image
3. ✅ Check for security issues on GitHub
4. ✅ Start container and monitor for 15-30 minutes
5. ✅ Review all created files
6. ✅ Decide if you trust it enough to continue

## Questions?

- Review `SAFETY_GUIDE.md` for detailed explanations
- Check official docs: https://docs.molt.bot
- GitHub repo: https://github.com/moltbot/moltbot

---

**Remember**: No security measure is perfect. Stay vigilant, monitor actively, and stop immediately if you see anything suspicious.
