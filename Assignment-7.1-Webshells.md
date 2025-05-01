# Assignment 7.1 WebShells


💡When exploiting pippin, you likely made use of a webshell to get access to /etc/passwd on the target.  In this Assignment, you are going to dive a little deeper into how this actually works.


# Preparation

On Kali, create a directory for this purpose called webshell.  In this directory
●   Create a file with html content called index.html. 
●   Copy /usr/share/webshells/php/simple-backdoor.php to the directory

![image](https://github.com/user-attachments/assets/7f6b4520-e408-4752-add4-0c2cafcb5845)


# PHP Web Server

Just as we did with python's HTTP.Server Module, we can invoke a simple web server with  PHP.  Here's the syntax.  If you are using a high port (>1024) you don't need to be root.  Let's do that instead of having a root invoked webshell on our box.  Make sure you are listening on 127.0.0.1 and not 0.0.0.0 or your actual IP address.   By listening on 127.0.0.1, we are not exposing our webshell to remote parties.

Open another terminal and examine the contents of your php file. This extraordinarily simple file has been a tool used in many exploits. Note that the Get Request Parameter 'cmd' contains the string to be executed. To use it properly, spaces need to be replaced with '+'. Not all webshells have this issue.


![image](https://github.com/user-attachments/assets/c55f3df2-b75d-4324-b313-f11dabce5b0b)


![image](https://github.com/user-attachments/assets/db9986f4-32a2-4863-99c0-3dda9fdc3cf7)

### Deliverable 1: 
Provide a screenshot of your own /etc/passwd dump similar to the one below

![image](https://github.com/user-attachments/assets/5767fa14-978e-4983-b8d0-fa19117ddc7e)

![image](https://github.com/user-attachments/assets/1deb2a6c-ec5a-4241-b10a-ffacab31d031)


### Deliverable 2. 

Continuing your use of curl or your webbrowser and webshell, get/do the following:
●   IP Address Information

![image](https://github.com/user-attachments/assets/c32f0350-59f0-4a9d-8074-d87e5dca2298)

●   Current User

![image](https://github.com/user-attachments/assets/094665c9-74b7-44b9-87bc-697d5009f3aa)


●   Try using your webshell and echo to create a script.sh file that has an arbitrary command in it.

![image](https://github.com/user-attachments/assets/d8083798-1ae9-4c65-b398-66b2d8709f5f)

●   Change script.sh to executable + Run your script.sh file…here's an example:

![image](https://github.com/user-attachments/assets/ff24c855-96ac-4119-9c44-c9a43accd823)

