The devops team of xFusionCorp Industries is working on to setup centralised logging management system to maintain and analyse server logs easily. Since it will take some time to implement, they wanted to gather some server logs on a regular basis. At least one of the app servers is having issues with the Apache server. The team needs Apache logs so that they can identify and troubleshoot the issues easily if they arise. So they decided to create a Jenkins job to collect logs from the server. Please create/configure a Jenkins job as per details mentioned below:

Click on the Jenkins button on the top bar to access the Jenkins UI. Login using username admin and password Adm!n321

1. Create a Jenkins jobs named copy-logs.

2. Configure it to periodically build every 12 minutes to copy the Apache logs (both access_log and error_log) from App Server 3 (stapp03) from the default logs location to location /usr/src/sysops on the Storage Server.

3. Build the job at least once so that the logs are copied and can be verified.

Note:

1. You might need to install some plugins and restart Jenkins. We recommend selecting Restart Jenkins when installation is complete and no jobs are running in the update centre. Refresh the page if the UI gets stuck after a restart.

2. Define the cron expression as required (e.g. */10 * * * * to run every 10 minutes).

3. For scenarios that require web UI changes, take screenshots or record your work (e.g. using loom.com) so you can share it for review if the task is marked incomplete.

# Solution : 

### 1. SSH into Jenkins server, create ssh-keygen to copy it both storage server and app server.
```
ssh jenkins@jenkins
ssh-keygen -t ed25519 -N "" -f /var/lib/jenkins/.ssh/id_ed25519

ssh-copy-id -i /var/lib/jenkins/.ssh/id_ed25519.pub banner@stapp03
ssh-copy-id -i /var/lib/jenkins/.ssh/id_ed25519.pub natasha@ststor01
```
![Screenshots](Screenshots/Screenshot-1.png)

### 2. Verify SSH and target directories
```
ssh -o StrictHostKeyChecking=no banner@stapp03 "ls -la /var/log/httpd/"
ssh -o StrictHostKeyChecking=no natasha@ststor01 "sudo mkdir -p /usr/src/sysops && sudo chmod 777 /usr/src/sysops"
```
![Screenshots](Screenshots/Screenshot-2.png)

### 3. Open Jenkins UI --> Settings --> Plugins --> Available Plugins --> SSH

### 4. Create a job named copy-logs. In job configuration --> Triggers --> Build Periodically
```
*/12 * * * *
```
![Screenshots](Screenshots/Screenshot-3.png)

### 5. In job configuration --> Build Steps --> Execute Shell
```
mkdir -p /tmp/apache_logs_copy
ssh -o StrictHostKeyChecking=no banner@stapp03 "cat /var/log/httpd/access_log" > /tmp/apache_logs_copy/access_log
ssh -o StrictHostKeyChecking=no banner@stapp03 "cat /var/log/httpd/error_log" > /tmp/apache_logs_copy/error_log
scp -o StrictHostKeyChecking=no /tmp/apache_logs_copy/access_log /tmp/apache_logs_copy/error_log natasha@ststor01:/usr/src/sysops/
rm -rf /tmp/apache_logs_copy

```
![Screenshots](Screenshots/Screenshot-4.png)

### 6. Build the job now. 
![Screenshots](Screenshots/Screenshot-5.png)