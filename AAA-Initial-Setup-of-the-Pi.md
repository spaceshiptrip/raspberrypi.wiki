Things ya gotta do:

1. For Labist Pi boards, the OS card slot is on the bottom top side, PUT CARD THERE
1. When you set it up, even if you're using hardwire, enable and connect to wireless.  It'll save grief later.
1. Enable ssh:
    1. `sudo raspi-config`
    1. Many settings there, one of them is the `Interfacing Options` Choose that
    1. Enable ssh
    1. DONE
1. Setting up static ip:
    1. `ifconfig | grep inet` --> Grab the `eth0` since `wlan0` is the wireless\
    1. `route -n` --> get the router IP
    1. `sudo vim /etc/dhcpcd.conf`
    1. Add the static information:
       ```
       # This is an example replace with your specific information
       interface eth0
       static ip_address=192.168.1.4
       static routers=192.168.1.1
       static domain_name_servers=8.8.8.8
       ```
    1. reboot
    1. DONE
1. Check how much space is left: `df -H`
1. see what hardware is on the network:
    ```
    sudo apt install nmap
    nmap -sP 192.168.1.0/24
    ```
1. Things you should think of installing:
   * `sudo apt install screen`
      * this should be installed when running headless
        