There is a requirement to create a Jenkins job to automate the database backup. Below you can find more details to accomplish this task:

Click on the Jenkins button on the top bar to access the Jenkins UI. Login using username admin and password Adm!n321.

Create a Jenkins job named database-backup.

Configure it to take a database dump of the kodekloud_db01 database present on the App server (stapp01) in Stratos Datacenter, the database user is kodekloud_roy and password is asdfgdsd.

The dump should be named in db_$(date +%F).sql format, where date +%F is the current date.

Copy the db_$(date +%F).sql dump to the Storage server (ststor01) under location /home/natasha/db_backups.

Further, schedule this job to run periodically at */10 * * * * (please use this exact schedule format).

Note:

You might need to install some plugins and restart Jenkins service. So, we recommend clicking on Restart Jenkins when installation is complete and no jobs are running on plugin installation/update page i.e update centre. Also, Jenkins UI sometimes gets stuck when Jenkins service restarts in the back end. In this case please make sure to refresh the UI page.

Please make sure to define you cron expression like this */10 * * * * (this is just an example to run job every 10 minutes).

For these kind of scenarios requiring changes to be done in a web UI, please take screenshots so that you can share it with us for review in case your task is marked incomplete. You may also consider using a screen recording software such as loom.com to record and share your work.

# Solution : 

### 1. SSH into Jenkins server, create ssh-keygen to copy it both storage server and app server.
```
ssh jenkins@jenkins
ssh-keygen -t ed25519 -N "" -f /var/lib/jenkins/.ssh/id_ed25519

ssh-copy-id -i /var/lib/jenkins/.ssh/id_ed25519.pub tony@stapp01
ssh-copy-id -i /var/lib/jenkins/.ssh/id_ed25519.pub natasha@ststor01
```
![Screenshots](Screenshots/Screenshot-1.png)

### 2. Open Jenkins UI --> Settings --> Plugins --> Available Plugins
![Screenshots](Screenshots/Screenshot-2.png)

### 3. Create a job named database-job. In job configuration --> Triggers --> Build Periodically
```
*/10 * * * *
```
![Screenshots](Screenshots/Screenshot-3.png)

### 4. In job configuration --> Build Steps --> Execute Shell
```
DUMP_FILE="db_$(date +%F).sql"
ssh -o StrictHostKeyChecking=no <app-user>@stapp01 "MYSQL_PWD='asdfgdsd' mysqldump -u kodekloud_roy -h localhost kodekloud_db01" > "/tmp/${DUMP_FILE}"
ssh -o StrictHostKeyChecking=no natasha@ststor01 "mkdir -p /home/natasha/db_backups"
scp -o StrictHostKeyChecking=no "/tmp/${DUMP_FILE}" "natasha@ststor01:/home/natasha/db_backups/${DUMP_FILE}"
rm -f "/tmp/${DUMP_FILE}"
```
![Screenshots](Screenshots/Screenshot-4.png)

### 5. Build the job now. 
![Screenshots](Screenshots/Screenshot-5.png)