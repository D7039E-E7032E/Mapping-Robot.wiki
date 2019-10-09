### ssh onto 1 robot
To ssh onto the robot for dev purposes do the following:

`ssh vision@130.240.65.209`

If server is down, you need to restart ssh

`sudo service ssh restart`

### For multiple robots

One station is running a ssh server, all other communicating units are configured as clients.

To install the ssh server do the following:

`sudo apt-get install openssh-client`

Both server and client needs to be installed on the server machine.

`sudo apt-get install openssh-server ii.`

Check if the ssh server is running on the machine:

`sudo service ssh status`

Alternatively run:

`ssh localhost`