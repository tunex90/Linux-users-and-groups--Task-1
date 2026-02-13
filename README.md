# Linux-users-and-groups--Task-1
This repository is for my task 1 - Setting up Infrastructure servers of a small business business called Payville Inc. I have created users, groups, directories and assigned the right users to each group as well as the right permissions.
Employees:

Andrew, System Administrator
Julius, Legal
Chizi, Human Resource Manager
Jeniffer, Sales Manager
Adeola, Business Strategist
Bach, CEO
Gozie, IT intern
Ogochukwu, Finance Manager 
 


Company Documents (Directories):

Finance Budgets
Contract Documents
Business Projections
Business Models
Employee Data
Company Vision and Mission Statement
Server Configuration Script


SUBMISSION: Write the steps you took to execute the task, and the commands used for each step. 
Create a github repo and put the submission in the Readme.md
Include screenshots of your users and directories.
 


Steps I have taken:

Create users; command sudo adduser
Determine the group names and create the groups; command sudo addgroup
Create directories; command mkdir
Add users to the right group; command sudo usermod -aG groupname username
Assign the right owner to the right group; command sudo chown newuser newgroup directory
Assign the right permission to the right user and group; command sudo chmod r+w+x 
