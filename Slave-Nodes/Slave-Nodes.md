The Nautilus DevOps team has installed and configured new Jenkins server in Stratos DC which they will use for CI/CD and for some automation tasks. There is a requirement to add all app servers as slave nodes in Jenkins so that they can perform tasks on these servers using Jenkins. Find below more details and accomplish the task accordingly.

Click on the Jenkins button on the top bar to access the Jenkins UI. Login using username admin and password Adm!n321.

1. Add all app servers as SSH build agent/slave nodes in Jenkins. Slave node name for app server 1, app server 2 and app server 3 must be App_server_1, App_server_2, App_server_3 respectively.

2. Add labels as below:

App_server_1 : stapp01

App_server_2 : stapp02

App_server_3 : stapp03

3. Remote root directory for App_server_1 must be /home/tony/jenkins, for  App_server_2 must be /home/steve/jenkins and for  App_server_3 must be /home/banner/jenkins.

4. Make sure slave nodes are online and working properly.

Note:

1. You might need to install some plugins and restart Jenkins service. So, we recommend clicking on Restart Jenkins when installation is complete and no jobs are running on plugin installation/update page i.e update centre. Also, Jenkins UI sometimes gets stuck when Jenkins service restarts in the back end. In this case, please make sure to refresh the UI page.


2. For these kind of scenarios requiring changes to be done in a web UI, please take screenshots so that you can share it with us for review in case your task is marked incomplete. You may also consider using a screen recording software such as loom.com to record and share your work.

# Solution :

### 1. SSH into Jenkins server, create keygen --> transfer it to App Servers and install java.
```
ssh jenkins@jenkins
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519

for host_user in tony@stapp01 steve@stapp02 banner@stapp03; do
  ssh-copy-id -i /var/lib/jenkins/.ssh/id_ed25519.pub "$host_user"
  jenkins ssh -o StrictHostKeyChecking=no "$host_user" "java -version || sudo yum install -y java-17-openjdk || sudo yum install -y java-21-openjdk"
done
```
![Screenshots](Screenshots/Screenshot-1.png)

### 2. Open jenkins UI --> Settings --> Manage Plugins --> Install Plugins
![Screenshots](Screenshots/Screenshot-2.png)

### 3. Settings --> Credentials --. Add SSH Username with private key. 
![Screenshots](Screenshots/Screenshot-3.png)

### 4. Settings --> Nodes --> New Node --> Node name (App_server)
![Screenshots](Screenshots/Screenshot-4.png)

### 5. In Nodes configuration 
```
Remote root directory --- home/app_server/jenkins

Launch Method --> Launch agents via SSH --> Host (stapp01) --> tony --> Non verifying strategy
```
![Screenshots](Screenshots/Screenshot-5.png)

### 6. Use can see all the new nodes running. 
![Screenshots](Screenshots/Screenshot-6.png)