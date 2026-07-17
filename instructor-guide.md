# Instructor Guide

Validate after provisioning:

```bash
# kali-attacker
curl http://172.20.0.10:5000/

# webapp-vm
docker ps
curl -I http://127.0.0.1:8080/admin
curl http://169.254.169.254/latest/meta-data/instance-id

# minio-storage
mc ls local/techcorp-backups

# docker-host
docker version
docker ps
ss -lntp | grep 2222
```

The configured image and flavor names must exist in your CyberRangeCZ deployment. Replace `kali` or `standard.medium` when your installation uses different names.
