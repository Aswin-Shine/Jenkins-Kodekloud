One of the DevOps engineers was working on to create a Dockerfile for Nginx. We need to build an image using that Dockerfile. The deployment must be done using a Jenkins pipeline. Below you can find more details about the same.

Click on the Jenkins button on the top bar to access the Jenkins UI. Login using username admin and password Adm!n321.

Similarly, click on the Gitea button on the top bar to access the Gitea UI. Login using username sarah and password Sarah_pass123. There is a repository named sarah/web in Gitea.

Create a Jenkins pipeline job named nginx-container with the following requirements:

The pipeline must have exactly one stage named Build (name is case sensitive).

In the Build stage, the pipeline must run the build on App Server 1 (stapp01): on that server, clone the repository sarah/web from Gitea, build a Docker image named stregi01.stratos.xfusioncorp.com:5000/nginx:latest using the Dockerfile in the cloned repo, and push that image to the registry stregi01.stratos.xfusioncorp.com:5000.

Add credentials in Jenkins for the App Server 1 user (tony) so the pipeline can run commands on stapp01 (e.g. store the user's password as a secret and use it for SSH).

Build the nginx-container job at least once after configuring it (the image must be built and pushed so it can be verified).

Note:

You might need to install some plugins and restart Jenkins service. So, we recommend clicking on Restart Jenkins when installation is complete and no jobs are running on plugin installation/update page i.e update centre. Also, Jenkins UI sometimes gets stuck when Jenkins service restarts in the back end. In this case, please make sure to refresh the UI page.

For these kind of scenarios requiring changes to be done in a web UI, please take screenshots so that you can share it with us for review in case your task is marked incomplete. You may also consider using a screen recording software such as loom.com to record and share your work.

# Solution : 

### 1. SSH into Jenkins server and transfer key to app server. 
```
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
ssh-copy-id -i /var/lib/jenkins/.ssh/id_ed25519.pub tony@stapp01

# Copy the private key 
cat /var/lib/jenkins/.ssh/id_ed25519
```
![Screenshots](Screenshots/Screenshot-1.png)
![Screenshots](Screenshots/Screenshot-2.png)

### 2. Login into Jenkins UI, Install requied plugins (SSH agent, Pipeline)

### 3. Settings --> Credentials --> New Credentials --> SSH with private key
![Screenshots](Screenshots/Screenshot-3.png)

### 4. Username (tony) --> Private key
![Screenshots](Screenshots/Screenshot-4.png)

### 5. Open the Gitea UI and copy the git repo url
![Screenshots](Screenshots/Screenshot-5.png)

### 6. Jenkins dasboard --> Create a job (nginx-container) --> Pipeline
![Screenshots](Screenshots/Screenshot-6.png)

### 7. In configuration --> Pipeline Script 
```
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: '<YOUR_SSH_CRED_ID>',
                    keyFileVariable: 'SSH_KEY_FILE'
                )]) {
                    sh '''
                        ssh -i "$SSH_KEY_FILE" -o StrictHostKeyChecking=no tony@stapp01 '
                            set -e
                            rm -rf /tmp/web && mkdir -p /tmp/web
                            git clone https://3000-port-ihdxu6iymffukkv5.labs.kodekloud.com/sarah/web.git /tmp/web
                            cd /tmp/web
                            docker build -t stregi01.stratos.xfusioncorp.com:5000/nginx:latest .
                            docker push stregi01.stratos.xfusioncorp.com:5000/nginx:latest
                        '
                    '''
                }
            }
        }
    }
}
```
![Screenshots](Screenshots/Screenshot-7.png)

### 8. Build the job. 
![Screenshots](Screenshots/Screenshot-8.png)
![Screenshots](Screenshots/Screenshot-9.png)