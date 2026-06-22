# Quick Reference - GitHub Push & Deploy

## ⚡ **30-Minute Deployment Plan**

### **Minute 1-5: Generate SSH Key**
```powershell
# Windows PowerShell
ssh-keygen -t rsa -b 4096 -f C:\Users\AnilKamathM\.ssh\wsl_key -N ""
Get-Content C:\Users\AnilKamathM\.ssh\wsl_key.pub
```

### **Minute 6-10: Add SSH Key to WSL**
```bash
# WSL Terminal
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
# Paste public key, save (Ctrl+X, Y, Enter)
chmod 600 ~/.ssh/authorized_keys
```

### **Minute 11-15: Setup WSL (Run Once)**
```bash
# WSL Terminal
sudo apt-get update
sudo apt-get install docker.io openjdk-17-jdk maven git openssh-server -y
sudo usermod -aG docker $USER
sudo service ssh start
mkdir -p ~/spring-app
```

### **Minute 16-20: Push to GitHub**
```bash
# Windows Command Prompt
cd C:\Users\AnilKamathM\spring-app
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/spring-app.git
git branch -M main
git push -u origin main
```

### **Minute 21-25: Add GitHub Secrets**

Go to: **GitHub Repo → Settings → Secrets → New secret**

```
WSL_HOST = localhost
WSL_USERNAME = (your WSL username)
WSL_SSH_KEY = (paste from C:\Users\AnilKamathM\.ssh\wsl_key)
WSL_SSH_PORT = 22
```

### **Minute 26-30: Deploy**
```bash
# Windows Command Prompt
cd C:\Users\AnilKamathM\spring-app
echo "# Deployment" >> README.md
git add README.md
git commit -m "Trigger GitHub Actions"
git push origin main
```

Then go to GitHub → **Actions** tab and watch it deploy! ✅

---

## 🔍 **Verify Deployment**

### In WSL Terminal:
```bash
# Check container
docker ps

# Test app
curl http://localhost:8080/api/users/health

# View logs
docker logs spring-app
```

---

## 🛠️ **Essential Commands**

### **GitHub Push**
```bash
git status
git add .
git commit -m "message"
git push origin main
```

### **Docker in WSL**
```bash
docker ps                    # See running containers
docker logs spring-app       # View logs
docker stop spring-app       # Stop container
docker restart spring-app    # Restart container
```

### **SSH in WSL**
```bash
sudo service ssh start       # Start SSH
sudo service ssh status      # Check SSH
```

### **Test API**
```bash
curl http://localhost:8080/api/users/health
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com","phoneNumber":"123"}'
```

---

## 🆘 **If Something Goes Wrong**

### SSH Not Working
```bash
# In WSL
sudo service ssh restart
sudo service ssh status
```

### Container Won't Start
```bash
# In WSL
docker logs spring-app
docker ps -a
docker rm spring-app
```

### Git Authentication Failed
```bash
# Windows
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Docker Image Won't Build
```bash
# In WSL
docker build --no-cache -t spring-app:latest .
```

---

## 📊 **Workflow Status**

After pushing to GitHub:

1. ✅ **Tests run on GitHub** (2-3 min)
2. ✅ **SSH connects to WSL** (10 sec)
3. ✅ **Docker builds image** (1-2 min)
4. ✅ **Container starts** (10 sec)
5. ✅ **Health check passes** (5 sec)

**Total time: ~5 minutes**

---

## 🎯 **Common Errors & Fixes**

| Error | Fix |
|-------|-----|
| `SSH: Connection refused` | `sudo service ssh start` in WSL |
| `Permission denied (publickey)` | Check `~/.ssh/authorized_keys` permissions |
| `Docker: command not found` | Reinstall or restart: `sudo service docker start` |
| `fatal: not a git repository` | Run from project root: `cd C:\Users\AnilKamathM\spring-app` |
| `Failed to build image` | Check Dockerfile: `docker build -t spring-app:latest .` |

---

## ✅ **Success Indicators**

You know it's working when:
- [ ] GitHub Actions shows "✓ All checks passed"
- [ ] WSL container shows in `docker ps`
- [ ] `curl http://localhost:8080/api/users/health` returns "Application is running"
- [ ] GitHub Actions logs show "Deployment completed successfully!"

---

**Start with the 30-minute plan above! 🚀**
