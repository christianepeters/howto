# Ubuntu 26.04 Initial Configurations

Most of those are my standard configs that I've been using for years. 
For trouble-shooting (e.g., sound on Acer Chromebook Plus 514) I used [claude.ai](https://claude.ai/).

Random order:

## Updates

```bash
sudo apt update
sudo apt upgrade
```


## Default editor
Change to `vim`:
```bash
sudo apt update
sudo apt install vim
sudo update-alternatives --config editor
```

## Terminal bell
* Go into terminal preferences and disable terminal bell in profiles
* disable `Restore Session` and `Restore Window Size`


## Chrome

Download .deb from google.com/chrome

```bash
sudo dkpg -i google-chrome-stable_current_amd64.deb
cd /usr/bin
sudo ln -sf google-chrome chrome
```

In case there are some issues with dependencies use
```bash
sudo dpkg -i google-chrome-stable_current_amd64.deb
sudo apt-get install -f
```

## Change Desktop background
* Go to Settings and change the picture

## Disable overlay scrollbars

Add the following lines to the `.profile` file:

```bash
vi ~/.profile # add the following two lines; then logout/login
export GTK_OVERLAY_SCROLLING=0
gdbus call --session --dest org.freedesktop.DBus --object-path /org/freedesktop/DBus --method org.freedesktop.DBus.UpdateActivationEnvironment '{"GTK_OVERLAY_SCROLLING": "0"}'
``` 

## CTRL ALT BACKSPACE
* Enable x server kill (ctrl alt backspace) 
```bash
sudo dpkg-reconfigure keyboard-configuration
``` 
Not sure that worked on Ubuntu 26.04. TBC.


## Keyboard shortcuts 
* Go to Settings -> Keyboard -> Shortcuts
* add xkill
* add maximize vertically (alt+w)
* 'new terminal' shortcut change to super+n,
* Application vs Window switcher
	* Switch Applications Alt-Tab groups windows
	* Switch windows of an application Alt+`

## Copy files from USB drive: 
* home 

## Browser
* move old .mozilla preference folder to new installation

## Enable backspace in firefox
* about:config look for "backspace action" or so and set to 0 

## git
```bash
sudo apt install git
``` 

## ssh 
Change permissions on private keys:
```bash
chmod 600 id_rsa
``` 

## Permissions on .gnupg
Set ownership to your own user and primary group
```bash
chown -R "$USER:$(id -gn)" ~/.gnupg
``` 

Set permissions to read, write, execute for only yourself, no others
```bash
chmod 700 ~/.gnupg
``` 

Set permissions to read, write for only yourself, no others
```bash
chmod 600 ~/.gnupg/*
``` 

## Clock
Show seconds and date in status bar:

```bash
gsettings set org.gnome.desktop.interface clock-show-seconds true
``` 

## Sound on Acer Chromebook Plus 514

No sound: no mic or speakers detected.
```bash
aplay -l
dmesg | grep -i "audio\|snd\|sound" | tail -20
```

Claude AI: "ALSA only sees HDMI audio outputs, not the internal speakers or headphone jack. The internal audio (SOF/SoundWire) is not being detected at all.
This is a known issue with AMD Mendocino Chromebooks. They use a Sound Open Firmware (SOF) audio stack that needs specific UCM (Use Case Manager) configuration files that aren't included in Ubuntu 26.04 by default."

Fix:
```bash
git clone https://github.com/WeirdTreeThing/chromebook-linux-audio /tmp/cbl-audio
cd /tmp/cbl-audio
sudo python3 setup-audio
```
Reboot and it works.


## Tor

Download Tor bundle from https://www.torproject.org/
```bash
tar -xf tor-browser-linux-x86_64-*.tar.xz 
```

## Markdown viewer
* Install "Markview Preview Plus" extension in Chrome
([Chrome web store link](https://chromewebstore.google.com/detail/markdown-preview-plus/febilkbfcbhebfnokafefeacimjdckgl))
* Allow local access to URLs in the extension settings

## print to pdf
```bash
sudo apt install printer-driver-cups-pdf
``` 

## iphone pictures
* .heif to JPG conversion
```bash
sudo apt update
sudo apt install libheif-examples libheif-plugin-libde265
``` 

Convert using
```bash
for file in *.heic; do heif-convert $file ${file/%.heic/.jpg}; done
``` 

## eid viewer
* See my [eid-howto.md](eid-howto.md).


## Docker
```bash
sudo apt install docker docker.io
``` 


## Other programs
```bash
sudo apt install aspell aspell-de aspell-en aspell-fr aspell-nl audacious audacity baobab bash-completion bzip2 calibre curl elinks ffmpeg ftp gedit gparted lame libreoffice mplayer meld mplayer openssl pandoc pari-gp pavucontrol subversion texlive-base unison vlc
``` 


## truecrypt
Copy files, check signature, untar:
```bash
truecrypt-7.1a-linux-x64.tar.gz
truecrypt-7.1a-linux-x64.tar.gz.sig
``` 

Run:
```bash
./truecrypt-7.1a-setup-x64
``` 

