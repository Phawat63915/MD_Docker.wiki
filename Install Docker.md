### Install
```bash
sudo bash < <(curl -s https://get.docker.com/)
```
<details><summary>Install Step by Step</summary>

1. Update and Upgrade
```bash
sudo apt-get update -y
```
2. Next, install a few prerequisite packages which let apt use packages over HTTPS:
```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
3. Then add the GPG key for the official Docker repository to your system:
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
4. Add the Docker repository to APT sources:
```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```
5. Next, update the package database with the Docker packages from the newly added repo:
```bash
sudo apt-get update -y
```
6. Make sure you are about to install from the Docker repo instead of the default Ubuntu 16.04 repo:
```bash
apt-cache policy docker-ce
```
7. Finally, install Docker:
```bash
sudo apt-get install docker-ce -y
```
8. Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it's running:
```bash
sudo systemctl status docker
```

</details>

### Uninstall
```bash
dpkg -l | grep -i docker && apt remove docker* -y && apt autoremove docker* -y && sudo apt-get autoclean && sudo rm -rf /var/lib/docker && sudo rm -rf /etc/docker && sudo rm -rf /var/run/docker.sock && sudo rm -rf /var/run/docker.pid && sudo rm -rf /var/run/docker
```
