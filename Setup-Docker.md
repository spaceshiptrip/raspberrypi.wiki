1. `sudo apt-get update`
1. `sudo apt-get upgrade`
1. `curl -fsSL https://get.docker.com -o get-docker.sh`
1. `sudo sh get-docker.sh`
1. `sudo groupadd docker`
1. `sudo usermod -aG docker pi`
1. At this point you need to log out and log back in for permissions to take into effect
1. `docker version`
    1. If you are getting permissions issues, look at: https://www.digitalocean.com/community/questions/how-to-fix-docker-got-permission-denied-while-trying-to-connect-to-the-docker-daemon-socket
    1. You probably screwed up setting the group and user
1. `docker run hello-world`
