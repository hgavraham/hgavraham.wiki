### OctoPrint 1.3.12+
SSH into your machine <br>
Activate the virtual environment. On OctoPi: `source ~/oprint/bin/activate` <br>
Run octoprint user password <user> with <user> being the name of the user for who you want to reset the password, <br> 
e.g. `octoprint user password test` for changing the password of the user named _test_. <br> 
It will prompt you for a new password and then set it on the user. <br>
Restart OctoPrint for your changes to take effect, using `sudo service octoprint restart` or similar. <br>

[Source](https://community.octoprint.org/t/i-forgot-my-octoprint-password-how-can-i-reset-it/215)
