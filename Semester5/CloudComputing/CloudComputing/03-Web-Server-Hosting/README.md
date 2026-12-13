# Web Server Hosting

Hosted my portfolio site with Apache on the Ubuntu Server VM (192.168.121.133).

## Steps
Checked internet access with `ping`, installed Apache, Git and OpenSSH, then:

```bash
sudo systemctl enable --now apache2
sudo systemctl status apache2
git clone https://github.com/bambi-bit/bambi-bit.github.io.git ~/site
sudo rm -f /var/www/html/index.html
sudo cp -r ~/site/. /var/www/html/
sudo rm -rf /var/www/html/.git
sudo chmod -R a+rX /var/www/html
sudo ufw allow 80/tcp
ip a
```

The page was then opened in the host browser, and its HTML was retrieved from the terminal of a second Workstation VM.

## Screenshots

### ping
![08-ping](screenshots/08-ping.png)

### apache status
![09-apache-status](screenshots/09-apache-status.png)

### deploy site
![10-deploy-site](screenshots/10-deploy-site.png)

### ip address
![11-ip-address](screenshots/11-ip-address.png)

### host browser
![12-host-browser](screenshots/12-host-browser.png)

### vm access
![13-vm-access](screenshots/13-vm-access.png)
