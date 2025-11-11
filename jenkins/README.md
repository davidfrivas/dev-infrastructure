# Jenkins Setup

Local Jenkins instance for CI/CD pipeline development and testing.

## Quick Start
```bash
# Start Jenkins
docker compose up -d

# Stop Jenkins
docker compose down

# View logs
docker logs jenkins -f
```

## First Time Setup

1. Start Jenkins: `docker compose up -d`
2. Wait ~30 seconds for initialization
3. Get initial admin password:
```bash
   docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
4. Open http://localhost:8080 and paste the password
5. Install suggested plugins
6. Create your admin user

## Access

- **Web UI:** http://localhost:8080
- **Agent port:** 50000 (for build agents)

## Data Persistence

Jenkins data is stored in `./jenkins_home/` which is:
- Excluded from git (see `.gitignore`)
- Mounted as a volume for persistence between restarts
- Contains jobs, plugins, build history, and configurations

## Useful Commands
```bash
# Restart Jenkins
docker compose restart

# Update to latest LTS version
docker compose pull
docker compose up -d

# Backup Jenkins configuration
tar -czf jenkins-backup.tar.gz jenkins_home/

# Clean up (removes all data!)
docker compose down -v
rm -rf jenkins_home/
```

## Configuration

Edit `docker-compose.yml` to:
- Change ports
- Add environment variables
- Mount additional volumes
- Configure JVM options

## Learning Objectives

- Pipeline as Code (Jenkinsfile)
- Integration with Git repositories
- Docker-based build agents
- Automated testing with PyTest
- CI/CD best practices

## Troubleshooting

**Jenkins won't start:**
```bash
docker logs jenkins
```

**Permission issues:**
```bash
sudo chown -R 1000:1000 jenkins_home/
```

**Reset everything:**
```bash
docker compose down -v
rm -rf jenkins_home/
docker compose up -d
```