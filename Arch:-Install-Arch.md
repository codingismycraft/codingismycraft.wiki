## Connect to Wi-Fi if needed

If installing on a computer without direct connection to internet and using a Wi-Fi we need to connect to it.

We can verify if we are connected to the internet by running the `ip addr show` command and check if we only 
see the mac addresses which means that we need to connect to the internet.

We need to find the find the name of the wi-fi device we use the output of the above command and in most cases
it will be something like `wlan0`.  Once we have this name we can follow these steps to connect:

- Run the `iwctl` which will activate a secondary command prompt.
- To see the available Wi-FI networks run the following command:
```
[iwd]# station wlan0 get-networks
```
- Once you find the network name to connect to then type `exit` to get to the command line and run the following command:

```
iwctl --passphrase "<password>" station wlan0 connect <network-name>

```
now typing `ip addr show` should show the ip address that is assigned to the wireless device and we should be ready to go.

### Possible errors

##### Wi-Fi not recognized
(assuming the wi-fi device is wlan0)

```
adapter phy0 set-property Powered on
device wlan0 set-property Powered on
```

##### Enable Network
When you run the iwctl you should see the following output:

![image](https://github.com/user-attachments/assets/16cf92dc-1d9c-40dc-ac3c-ab80aa8a9be9)

If instead of enabled you see that the NetworkConfiguration is not enabled then you need to do the following 

- Create or update the file called `/etc/iwd/main.conf` adding to it the following section:

```
[General]
EnableNetworkConfiguration=true
```

- Stop / restart the `iwd` service:

```
systemctl stop iwd
systemctl start iwd

```


## Install arch 
Once we have connected to the internet we start the installation process by running the following command:

```
archinstall 
```
## Install git
```
cd
sudo pacman -S git
git config --global user.name "<your-name>"
git config --global user.email "<your-email>"
mkdir ~/repos
```

### Install google chrome
```
cd 
git clone https://aur.archlinux.org/google-chrome.git
cd google-chrome/
makepkg -is
google-chrome-stable 
```
Add a keyboard shortcut from `Ctrl + Alt + b` to `google-chrome-stable`

## Install vim from source

```
sudo pacman -Rs vim
 
git clone https://github.com/vim/vim.git
 
cd vim/src
 
./configure --with-features=huge --enable-multibyte --enable-rubyinterp \
--enable-python3interp --with-python-config-dir=/usr/lib/python3.12/config-3.12-x86_64-linux-gnu \
--enable-perlinterp --enable-luainterp --enable-gui=gtk2 --enable-cscope \
--prefix=/usr
 
sudo make install
```
## Check if using Wayland

```
echo $XDG_SESSION_TYPE
```

## Use X11 instead of Wayland
Edit the following file:
```
 sudo vim /etc/gdm/custom.conf 
```
and uncomment the following line:

```
#WaylandEnable=false
```

## Map Caps Lock to Escape

Use the `gnome-tweaks` utility.

## Install tmux

```
sudo pacman -S tmux
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
sudo pacman -S xclip
```

## Install konslole

```
sudo pacman -S konsole
```

in this question select the first option:
```
:: There are 2 providers available for qt6-multimedia-backend:
:: Repository extra
   1) qt6-multimedia-ffmpeg  2) qt6-multimedia-gstreamer
```
Add the `Ctrl + Alt + T` keyboard shortcut to konsole

## Install conky

```
sudo pacman -S conky
```
## Install dotfiles

```
cd ~/repos
git clone https://github.com/codingismycraft/dotfiles.git
cd dotfiles
./install.sh
```

#### Complete the vim installation

Start vim and run the following:
```
PluginInstall
```
At this point your vim screen should look similar to the following:

![image](https://github.com/user-attachments/assets/33043e41-2c6a-44ca-a696-7533bb4b090a)
 
To fix the above error message displayed in red:

```
cd ~.vim/bundle/YouCompleteMe
sudo pacman -S cmake
./install.py
```

Now starting vim the red message should not be there any more.

#### Complete the tmux installation

```
tmux
```
From the tmux session press prefix + I (capital i, as in Install) to fetch the plugin.

## Install virtualbox
```
sudo pacman -S virtualbox
```
 In this question answer 2
![image](https://github.com/user-attachments/assets/97b5feaf-ea8b-4fc3-8137-1c6a57036799)

## Install vagrant

```
sudo pacman -S vagrant
```

## Connect to the WiFi

If your computer is connecting to the internet using Wi-Fi then you need to 
run the following to make it visible to the rest of the lan (for more you 
can read [here](https://wiki.archlinux.org/title/Ad-hoc_networking).

First you need to get the name of the Wi-Fi device by running:

```
ip addr show
```

the wi-fi device will looks as follows:

```
3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether bc:03:58:2e:27:4b brd ff:ff:ff:ff:ff:ff

```
in this case the wi-fi device is `wlan0` for example.

```
ip link set <interface> down
sudo iw <interface> set type ibss
ip link set <interface> up
sudo systemctl restart ssh.d
```

