Use the adduser command to add a new user to system.  
adduser username  
  
![](https://github.com/acavataio/ITC-136/blob/master/Pic1.png)  
  
Set and confirm the new user's password at the prompt. A strong password is highly recommended!  
  
Set password prompts:  
Enter new UNIX password:  
Retype new UNIX password:  
passwd: password updated successfully  
  
![](https://github.com/acavataio/ITC-136/blob/master/Pic2.png)  
  
Follow the prompts to set the new user's information. It is fine to accept the defaults to leave all of this information blank.  
  
Use the usermod command to add the user to the sudo group.    
  
![](https://github.com/acavataio/ITC-136/blob/master/Pic1.png)  
  
usermod -aG sudo username  
By default, on Ubuntu, members of the sudo group have sudo privileges.  
  
Test sudo access on new user account  
Use the su command to switch to the new user account.    
  
![](https://github.com/acavataio/ITC-136/blob/master/Pic4.png)  
  
su - username  
  
As the new user, verify that you can use sudo by prepending "sudo" to the command that you want to run with superuser privileges.  
  
sudo command_to_run  
For example, you can list the contents of the /root directory, which is normally only accessible to the root user.    
  
![](https://github.com/acavataio/ITC-136/blob/master/Pic5.png)    
  
sudo ls -la /root  
The first time you use sudo in a session, you will be prompted for the password of the user account. Enter the password to proceed.  
