STEP 1: Launch and Setup Jenkins

Launch EC2 Instance
Launch a new EC2 Ubuntu instance (e.g., t2.micro).
Allow ports: 22 (SSH), 8080 (Jenkins), 80 (HTTP) in security group.
# Connect to EC2 using Git Bash:
ssh -i your-key.pem ubuntu@your-ec2-public-ip
# On EC2 terminal:
sudo apt update
sudo apt install openjdk-11-jdk -y
wget https://raw.githubusercontent.com/akshu20791/Deployment-script/main/jenkins.sh
chmod +x jenkins.sh
./jenkins.sh

STEP 2: Install Docker on EC2# 

sudo apt install docker.io -y
# Add Jenkins user to Docker group
sudo usermod -aG docker jenkins
# Restart Jenkins to apply group changes
sudo systemctl restart jenkins
# Reboot instance to apply permissions
sudo reboot

STEP 3: Create Application Repo

app.js
Dockerfile
Jenkinsfile
Push to GitHub
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main

STEP 4: Configure Jenkins Job

Create Pipeline Job
Go to http://<ec2-ip>:8080
Click New Item
Name: My-CI-CD-Pipeline
Type: Pipeline → OK

Configure GitHub Integration
Under Pipeline section:
Definition: Pipeline script from SCM
SCM: Git
Repo URL: https://github.com/skandakumar1992/Docker-image.git
Branch: main
Save and Run
Click Save
Click Build Now
Watch pipeline stages run (Build → Test → Deploy)

STEP 5: Trigger Build on Code Push

Install Webhook
In your GitHub repo:
Settings → Webhooks → Add webhook
URL: http://<your-ec2-ip>:8080/github-webhook/
Content type: application/json
Enable push events → Save
In Jenkins
Go to your pipeline job → Configure
Check "GitHub hook trigger for GITScm polling"

