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

### Errors

If you get the following or anything like it:
```
failed to create endpoint zealous_mcclintock on network bridge: failed to add the host (vethe655fd5) <=> sandbox (vethdd11eed) pair interfaces: operation not supported
```
1. Reboot your system.  There was probably a kernel update of some sort and your system just needs to be bounced.
1. If that doesn't fix it, here's more information on the issue:
https://serverfault.com/questions/738773/docker-failed-to-add-the-pair-interfaces-operation-not-supported


---

If your Docker container does not start, go into the docker shell and start debugging:

```
pi@takamine-pi:~/Workspaces/lovenancytorres.com/website/lovenancytorres $ docker run -it website /bin/sh
```

Where website = the container
