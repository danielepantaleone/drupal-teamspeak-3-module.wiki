Welcome to the drupal-teamspeak-3-module wiki!

###preamble

First I like to say that I am not the Author of this modul. But it is a great one so I start to support it by writing a documentation. If you like to reach me you can do so on drupal.org. at dinmikkith. If you have a GitHub account you send a message to @horvan - You are free to edit this an make it a bit nicer!

#Troubleshouting

If you have some trouble with this module don't worry. This guild will tell you step by step how to get a teamspeak-Viewer like the one at ts-viewer.com for your drupal installation.
## Setting up the TeamSpeak3 Server
1. Install the server as usual.
2. add your servers IP to the query_ip_whitelist.txt in the servers installation folder
3 restart the server
 ## Setting up your Client
Before you connect to your server go to Settings/Options --> Application 
1. Activate the checkbox "Use advanced rights system"
2. If you connected to your server dissconnect.


##Add advanced rights for the user group guest
use [This Guide](https://www.tsviewer.com/index.php?page=faq&id=6) to sset up advanced permissions for Teamspeak 3 guests. 
## Setting up the  module
1. yourdomain.com/admin/config/gaming/teamspeak
2. In Address: enter the Ip you have added to the whitelistfile on your server 127.0.0.1 may work (not tested)
3. Go to the authentications tab
4. Add a generic user-name like "ts-viewer" (without brackets)
5. Enter your servers Password and hit save
6 Set viewing rights by role at yourdomain.com/admin/people/permissions
7. Place the block wherever you like with the blocksystem at yourdomain.com/admin/structure/block 

##Tested with

At the time I was writing this guide I tested the module with:

drupal 7.41
Teamspeak Server 3.0.11.4