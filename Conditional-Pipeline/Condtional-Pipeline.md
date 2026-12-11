The development team of xFusionCorp Industries is working on to develop a new static website and they are planning to deploy the same on Nautilus App Server using Jenkins pipeline. They have shared their requirements with the DevOps team and accordingly we need to create a Jenkins pipeline job. Please find below more details about the task:

Click on the Jenkins button on the top bar to access the Jenkins UI. Login using username admin and password Adm!n321.

Similarly, click on the Gitea button on the top bar to access the Gitea UI. Login using username sarah and password Sarah_pass123. There under user sarah you will find a repository named web_app that is already cloned on App Server 1 under /var/www/html. sarah is a developer who is working on this repository.

Add a slave node named App Server 1. It should be labeled as stapp01 and its remote root directory should be /home/sarah/jenkins_agent (the repository is cloned under /var/www/html).

We have already cloned repository on App Server 1 under /var/www/html.

Apache is already installed on the app server and is running on port 8080.

Create a Jenkins pipeline job named devops-webapp-job (it must not be a Multibranch pipeline) and configure it to:

Add a string parameter named BRANCH.

It should conditionally deploy the code from web_app repository under /var/www/html on App Server 1, as this is the document root of the app server. The pipeline should have a single stage named Deploy ( which is case sensitive ) to accomplish the deployment.

The pipeline should be conditional, if the value master is passed to the BRANCH parameter then it must deploy the master branch, on the other hand if the value feature is passed to the BRANCH parameter then it must deploy the feature branch.

LB server is already configured. You should be able to see the latest changes you made by clicking on the App button. Please make sure the required content is loading on the main URL https://<LBR-URL> i.e there should not be a sub-directory like  https://<LBR-URL>/web_app etc.


Note:

You might need to install some plugins and restart Jenkins service. So, we recommend clicking on Restart Jenkins when installation is complete and no jobs are running on plugin installation/update page i.e update centre. Also, Jenkins UI sometimes gets stuck when Jenkins service restarts in the back end. In this case, please make sure to refresh the UI page.

For these kind of scenarios requiring changes to be done in a web UI, please take screenshots so that you can share it with us for review in case your task is marked incomplete. You may also consider using a screen recording software such as loom.com to record and share your work.

# Solution

### 1. SSH into jenkins, create a key with sarah user, transfer it to app server 1.
```
ssh jenkins@jenkins
ssh-keygen -t ed25519 -N "" -f /var/lib/jenkins/.ssh/id_sarah_ed25519
ssh-copy-id -i /var/lib/jenkins/.ssh/id_sarah_ed25519.pub sarah@stapp01

# Copy the private key.
cat /var/lib/jenkins/.ssh/id_sarah_ed25519
```
![Screenshots](Screenshots/Screenshot-1.png)

### 2. SSH into app server one and install java 
```
sudo yum install java-21-openjdk-headless -y
sudo alternatives --config java
```
![Screenshots](Screenshots/Screenshot-2.png)

### 3. Open Jenkins UI --> Settings --> Install Plugin (SSH Build Agents, Pipeline, Maxtrix Authorization Strategy)

### 4. Settings --> Credentials --> Add Credentials --> Add user with private ssh key. (ID - sarah-stapp01, Username - sarah)
![Screenshots](Screenshots/Screenshot-3.png)

### 5. Settings --> Nodes --> New Node --> Node name (App server 1) --> Nodes Configuration 
```
Remote root directory --- /home/sarah/jenkins_agent

label -- stapp01

Launch Method --> Launch agents via SSH --> Host (stapp01) --> sarah --> Non verifying strategy
```
![Screenshots](Screenshots/Screenshot-4.png)
![Screenshots](Screenshots/Screenshot-5.png)

### 6. Create a job named (devops-webapp-job) --> This job parameterized --> String Paramter (Name-BRANCH Default Value-master) in configuration --> Pipeline Script
```
pipeline {
    agent any
    parameters {
        string(name: 'BRANCH', defaultValue: 'master', description: 'Branch to deploy (master or feature)')
    }
    stages {
        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'sarah-stapp01',
                    keyFileVariable: 'SSH_KEY_FILE'
                )]) {
                    sh '''
                        set -e
                        if [ "$BRANCH" = "master" ] || [ "$BRANCH" = "feature" ]; then
                            ssh -i "$SSH_KEY_FILE" -o StrictHostKeyChecking=no sarah@stapp01 "
                                set -e
                                cd /var/www/html
                                git fetch --all
                                git checkout $BRANCH
                                git pull origin $BRANCH
                            "
                        else
                            echo "Unsupported BRANCH value: $BRANCH"
                            exit 1
                        fi
                    '''
                }
            }
        }
    }
}
```
![Screenshots](Screenshots/Screenshot-6.png)
![Screenshots](Screenshots/Screenshot-7.png)

### 7. Run the job. 
![Screenshots](Screenshots/Screenshot-8.png)