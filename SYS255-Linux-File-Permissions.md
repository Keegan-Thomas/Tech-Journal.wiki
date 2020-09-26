# Creating a new user 

to create a new user you can utilize the command useradd "name of the user" for example useradd john this would add the user john to the system. To give john a password you can use the command passwd "enter new password" for example 123 it will then ask for you to confirm the password. 

# Creating a group and adding a user 

To create a group it's fairly simple you use the command groupadd "name of the group". For example, groupadd management would create the group management. To add john the user we created earlier to this group we simply use the command usermod -aG management john 

# Adjusting rwx permissions 

For directories, this is a fairly easy adjustment for example we use the command mkdir management to create a management directory. In order to change rwx permissions, we must be in root or use sudo commands. to tie the management group to this directory we will need to use the command chgrp management /management/ this will allow us to change group commands for example if we use the command chmod g+rwx will give the management group read write and execute permission for all files in the folder. If there are confidential files stored in this directory we can use the command chmod o-rwx this command will remove all permissions for any users that are not the owner or in the user group. to change file permissions the only difference is you need to be in the directory for the files you are changing and you have to specify which file you are changing. For example, you can still use the same commands such as chgrp management topsecret.txt 