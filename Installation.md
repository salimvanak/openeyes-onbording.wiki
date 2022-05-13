# Operating system
Debian 11 "bullseye" from http://debian.org/ using the debian net install image.
* Partition the entire disk with a btrfs for the root file system.
* Under software selection, install only the *standard system utilities* and *SSH server*

Once installed, login as root and check all the packages are up to date with  
```
apt update
apt upgrade
```
# Configuring SSH server
Edit the file /etc/sshd_config and set the following
```
X11Forwarding no
PermitRootLogin no
```

# iptables configuration

# install Fail2Ban
'apt install fail2ban'


# Installing Docker.
As root `apt install docker.io`

# Installing the open eyes container 
Following the instructions at https://hub.docker.com/r/appertaopeneyes/web-allin1 and noting the error in the command line for creating the oe-web volume command.  The following creates two storage volumes oe-web for the web server data and oe-db for the mariadb/mysql database data directories.
```
docker volume create oe-web
docker volume create oe-db
docker run -it --name "openeyes" -v oe-web:/var/www/openeyes -v oe-db:/var/lib/mysql -p 80:80 -p 3306:3306 appertaopeneyes/web-allin1
```
The docker container can be started by
`docker start openeyes`

`docker top openeyes` to see the activity of the container.

Open eyes can now be accessed from http://IPADDRESS/ with the username and password are both *admin*