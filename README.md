Jenkins CI/CD Pipeline for Flask Application


1. Sample Flask Application Structure
Below files are in teh github repository: 
https://github.com/Subhadeep97/Jenkins-CI-CD-pipeline-for-flask-application-main

app.py
requirements.txt
test_app.py
2. Jenkinsfile
3. Jenkins Setup Steps


Install Jenkins:

# For Ubuntu/Debian
sudo apt update
sudo apt sudo apt install openjdk-21-jdk  python3-full python3-venv -y
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt update
sudo apt install jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins


Install Required Plugins:
Go to Jenkins Dashboard → Manage Jenkins → Manage Plugins


**Install these plugins**

Pipeline
Git
Email Extension Plugin
GitHub Integration Plugin


4. Configure Jenkins Pipeline

Create New Pipeline Job:

Jenkins Dashboard → New Item → Pipeline → Enter name "jenkins_CI-CD_pipeline"


Configure Pipeline:

Under "Pipeline" section:
Definition: Pipeline script from SCM
SCM: Git
Repository URL: Your forked repo URL
Branch: */main

Configure GitHub Webhook:

In GitHub repo: Settings → Webhooks → Add webhook
Payload URL: (https://isa-sweatless-joaquin.ngrok-free.dev//github-webhook/)
Content type: application/json
Events: Push events Enable GitHub hook trigger for GITScm polling

-- had to install ngrok for using localhost to be added in webhook


![alt text](SS3.jpg)

![alt text](SS4-1.jpg)



Configure Email Notifications:

Manage Jenkins → Configure System → Email Extension Plugin
SMTP server: smtp.gmail.com (for Gmail)
Port: 587
Username/Password: Your email credentials
able to get the emails when we are going to push anything on this repo.

Flask CI/CD Pipeline with Jenkins


**Prerequisites**

Jenkins server with Python 3 installed
Git configured on Jenkins server
Email SMTP settings configured


**Pipeline Stages**


Build: Creates virtual environment and installs Python dependencies
Test: Runs pytest unit tests in virtual environment
Deploy: Deploys app to staging environment using virtual environment


**Setup Instructions**


Fork this repository
Create Jenkins pipeline job
Configure webhook for automatic triggering
Update email address in Jenkinsfile


**Pipeline Triggers**

Automatic: Push to main branch
Manual: Build Now in Jenkins

---------------------------------

**Notifications**

Email sent on build success/failure
Check Jenkins console output for details

![alt text](SS5.jpg)

![alt text](image.png)