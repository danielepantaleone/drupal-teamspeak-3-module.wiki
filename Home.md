## Preamble

First I like to say that I am not the Author of this module, but it is a great one so I start to support it by writing a documentation. If you like to reach me you can do so on [drupal.org](https://www.drupal.org/) at [dinmikkith](https://www.drupal.org/u/dinmikkith). If you have a GitHub account you can send a message to [horvan](https://github.com/horvan).

## Setting up the TeamSpeak 3 Server

1. Install the Teamspeak 3 server as usual.
2. Add your IP of your webserver to the `query_ip_whitelist.txt` file in the Teamspeak 3 server installation folder.
3. Restart your Teamspeak 3 server.

## Setting up your Client

Before you connect to your server go to `Settings/Options --> Application`:  

1. Activate the checkbox "Use advanced rights system".  
2. If you connected to your server, reconnect.

## Create an Admin Server Query account on your Teamspeak 3 server.

To allow the module on inspect your Teamspeak 3 server status you need to setup an Admin Server Query account. To do so you referer to [this tutorial](https://www.youtube.com/watch?v=ndRc-wDBK8Y) that will guide you across the steps needed to accomplish this task. Once the account is created keep note of the login credentials since you will need them to setup the Drupal module.

## Setting up the  module

1. Navigate to `yourdomain.com/admin/config/gaming/teamspeak` (if you have clean URLs enabled).
2. In `Address` add the IP of your Teamspeak 3 server (you can use `127.0.0.1` if on the same machine).
3. Adjust server query port and virtual server id according to your Teamspeak 3 server configuration. Note that if you didn't change those settings on your Teamspeak 3 server you can leave default values.
4. Go to the `Authentication` tab and fill in your Teamspeak 3 Admin Server Query account credentials and save the configuration.
5. Navigate to `yourdomain.com/admin/people/permissions` to adjust permissions according to your needs.
6. Navigate to `yourdomain.com/admin/structure/block` and move the Teamspeak 3 block in a visible area of your theme.