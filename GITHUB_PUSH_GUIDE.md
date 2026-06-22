# Step-by-Step Guide: Push to GitHub & Deploy with GitHub Actions

## 📋 **Prerequisites Checklist**

Before starting, ensure you have:
- [ ] GitHub account created (github.com)
- [ ] WSL installed on Windows
- [ ] Docker installed in WSL
- [ ] Git installed in WSL
- [ ] SSH key generated for WSL

---

## 🔑 **Step 1: Generate SSH Key for WSL** (If not done)

### On Your Windows Machine (PowerShell):

```powershell
# Generate SSH key
ssh-keygen -t rsa -b 4096 -f C:\Users\AnilKamathM\.ssh\wsl_key -N ""

# Copy public key
Get-Content C:\Users\AnilKamathM\.ssh\wsl_key.pub
```

### In WSL Terminal:

```bash
# Add public key to authorized_keys
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# Copy the public key content from Windows to this file
nano ~/.ssh/authorized_keys
# Paste the key and save (Ctrl+X, Y, Enter)

chmod 600 ~/.ssh/authorized_keys

# Verify
ls -la ~/.ssh/
```

---

## 🚀 **Step 2: Push Code to GitHub**

### 2.1 Create Repository on GitHub

1. Go to https://github.com/new
2. Enter repository name: `spring-app`
3. Description: `Spring Boot REST API with Docker and CI/CD`
4. Choose: **Public** or **Private**
5. Click **Create repository**

### 2.2 Initialize Git & Push Code

Open **PowerShell** or **Command Prompt** on Windows:

```bash
cd C:\Users\AnilKamathM\spring-app

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: Spring Boot application with tests and Docker"

# Add remote (replace USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/spring-app.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main
```

**Expected Output:**
```
Enumerating objects: XX done.
Counting objects: 100% (XX/XX) done.
...
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

### ✅ Verify:
- Go to https://github.com/YOUR_USERNAME/spring-app
- You should see all your files!

---

## 🔐 **Step 3: Configure GitHub Secrets** (4 Required)

Go to: **GitHub Repository → Settings → Secrets and variables → Actions**

Click **New repository secret** for each:

### Secret 1: WSL_HOST
```
Name: WSL_HOST
Value: localhost (or your WSL IP if remote)
```

To find your WSL IP in WSL terminal:
```bash
hostname -I
# or
ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d/ -f1
```

### Secret 2: WSL_USERNAME
```
Name: WSL_USERNAME
Value: your_wsl_username
```

To find WSL username:
```bash
whoami
```

### Secret 3: WSL_SSH_KEY
```
Name: WSL_SSH_KEY
Value: (Paste entire private key content)
```

To get private key (run in PowerShell on Windows):
```powershell
Get-Content C:\Users\AnilKamathM\.ssh\wsl_key
```

Copy entire output (including BEGIN and END lines)

### Secret 4: WSL_SSH_PORT
```
Name: WSL_SSH_PORT
Value: 22
```

---

## 🖥️ **Step 4: Setup WSL Environment**

Open **WSL Terminal** and run:

```bash
# Update system
sudo apt-get update
sudo apt-get upgrade -y

# Install Docker (if not already installed)
sudo apt-get install docker.io -y

# Install Java 17 (if not already installed)
sudo apt-get install openjdk-17-jdk -y

# Install Maven (if not already installed)
sudo apt-get install maven -y

# Install Git (if not already installed)
sudo apt-get install git -y

# Add your user to docker group
sudo usermod -aG docker $USER
newgrp docker

# Create project directory
mkdir -p ~/spring-app

# Verify installations
docker --version
mvn --version
java --version
git --version
```

**Expected Output:**
```
Docker version 20.x.x
Apache Maven 3.9.x
openjdk version "17.x.x"
git version 2.x.x
```

---

## 🔑 **Step 5: Setup SSH Server in WSL** (Important!)

The GitHub Actions runner needs to SSH into your WSL. Let's enable SSH:

```bash
# Install SSH server
sudo apt-get install openssh-server -y

# Start SSH service
sudo service ssh start

# Verify SSH is running
sudo service ssh status

# Optional: Start SSH on WSL startup
echo "sudo service ssh start" >> ~/.bashrc

# Create .ssh directory
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# Copy public key (from Windows)
# Use the public key you generated earlier
nano ~/.ssh/authorized_keys
# Paste the content of C:\Users\AnilKamathM\.ssh\wsl_key.pub

chmod 600 ~/.ssh/authorized_keys

# Test SSH locally
ssh localhost
# Should connect without password if key is set up correctly
exit
```

---

## 📊 **Step 6: Verify GitHub Actions** (First Run)

### 6.1 Push a test commit

```bash
cd C:\Users\AnilKamathM\spring-app

# Make a small change
echo "# Deployment initiated" >> README.md

# Push
git add README.md
git commit -m "Trigger GitHub Actions"
git push origin main
```

### 6.2 Watch GitHub Actions

1. Go to your GitHub repository
2. Click **Actions** tab
3. You'll see the workflow running:
   - Name: `Test, Build Docker & Deploy to WSL VM`

### 6.3 Check Each Step

Click on the workflow run to see:
- ✅ **Job 1: Run Tests** - Should show 17 tests passing
- ✅ **Job 2: Build Docker & Deploy to VM** - Should show deployment steps

---

## 🧪 **Step 7: Verify Deployment in WSL**

Open **WSL Terminal** and run:

```bash
# Check if container is running
docker ps

# View logs
docker logs spring-app

# Test health endpoint
curl http://localhost:8080/api/users/health

# Expected response: "Application is running"
```

---

## 🧪 **Step 8: Test API Endpoints**

### In WSL Terminal:

```bash
# Create a user
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","phoneNumber":"1234567890"}'

# Get all users
curl http://localhost:8080/api/users

# Get specific user
curl http://localhost:8080/api/users/1

# Update user
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe"}'

# Delete user
curl -X DELETE http://localhost:8080/api/users/1
```

---

## 🔄 **Step 9: Continuous Deployment** (Going Forward)

Now every time you push to main:

1. GitHub Actions **tests your code**
2. GitHub Actions **SSH into WSL**
3. WSL **builds Docker image**
4. WSL **deploys container**
5. Application **automatically updates**

### Example Workflow:

```bash
# Make code changes
nano src/main/java/com/example/springapp/controller/UserController.java

# Commit and push
git add .
git commit -m "Add new feature"
git push origin main

# Watch: GitHub Actions → Actions tab
# Result: Application automatically deployed to WSL!
```

---

## 🆘 **Troubleshooting**

### Issue 1: "SSH Connection Refused"
```bash
# In WSL, verify SSH is running
sudo service ssh status

# If not running
sudo service ssh start
```

### Issue 2: "Permission denied (publickey)"
```bash
# Check SSH key permissions in WSL
ls -la ~/.ssh/
# Should show: -rw------- authorized_keys

# Fix if needed
chmod 600 ~/.ssh/authorized_keys
```

### Issue 3: "Docker command not found"
```bash
# In WSL, restart Docker
sudo service docker restart

# Or check if Docker is installed
docker --version
```

### Issue 4: "Git clone failed"
```bash
# Configure git in WSL
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Issue 5: "Container already exists"
```bash
# In WSL, manually stop/remove
docker stop spring-app
docker rm spring-app
```

---

## ✅ **Verification Checklist**

- [ ] GitHub repository created
- [ ] Code pushed to GitHub
- [ ] 4 GitHub secrets configured
- [ ] SSH key added to WSL authorized_keys
- [ ] SSH server running in WSL
- [ ] Docker running in WSL
- [ ] GitHub Actions workflow visible
- [ ] First workflow run successful
- [ ] Container running on WSL
- [ ] Health endpoint responding
- [ ] API endpoints tested

---

## 📊 **Status Check Command**

Run this in WSL to verify everything:

```bash
#!/bin/bash
echo "=== WSL Setup Status ==="
echo ""
echo "Docker:"
docker --version
echo ""
echo "Java:"
java --version
echo ""
echo "Maven:"
mvn --version
echo ""
echo "Git:"
git --version
echo ""
echo "SSH Server:"
sudo service ssh status | grep running
echo ""
echo "Docker Container:"
docker ps | grep spring-app
echo ""
echo "Health Check:"
curl -s http://localhost:8080/api/users/health
echo ""
echo "=== Status Complete ==="
```

---

## 🚀 **Summary**

| Step | Action | Status |
|------|--------|--------|
| 1 | Generate SSH key | ✅ |
| 2 | Push to GitHub | ✅ |
| 3 | Configure secrets | ✅ |
| 4 | Setup WSL | ✅ |
| 5 | Enable SSH in WSL | ✅ |
| 6 | Run first workflow | ✅ |
| 7 | Verify container | ✅ |
| 8 | Test API | ✅ |
| 9 | Continuous deployment | ✅ |

---

**You're ready to deploy! Follow these steps in order.** 🎉

If you get stuck on any step, let me know which step and I'll help debug! 🚀
