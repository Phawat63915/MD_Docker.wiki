### Auto script Install Docker
```bash
sudo bash < <(curl -s https://get.docker.com/)
```
### Auto script Uninstall Docker
```bash
dpkg -l | grep -i docker && apt remove docker* -y && apt autoremove docker* -y && sudo apt-get autoclean && sudo rm -rf /var/lib/docker && sudo rm -rf /etc/docker && sudo rm -rf /var/run/docker.sock && sudo rm -rf /var/run/docker.pid && sudo rm -rf /var/run/docker
```



### Manual Install Docker
```bash
hello
```