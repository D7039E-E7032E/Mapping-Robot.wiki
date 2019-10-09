One station is running a ssh server, all other communicating units are configured as clients.

To install the ssh server do the following:

`sudo apt-get install openssh-client`

Both server and client needs to be installed on the server machine.

`sudo apt-get install openssh-server ii.`

Check if the ssh server is running on the machine:

`sudo service ssh status`

Alternatively run:

`ssh localhost`