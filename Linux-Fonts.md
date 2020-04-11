[How to install Microsoft fonts in Linux office suites](https://www.pcworld.com/article/2863497/how-to-install-microsoft-fonts-in-linux-office-suites.html)

```bash
sudo apt-get install ttf-mscorefonts-installer

cd ~/
mkdir .fonts
fc-cache -f -v

sudo apt-get install cabextract
wget -qO- http://plasmasturm.org/code/vistafonts-installer/vistafonts-installer | bash
```