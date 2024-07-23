The most useful utility when it comes to sound in arch is `alsamixer` which can be installed as follows:
```
sudo pacman -S alsa-utils
```

Using alsamixer after selecting the sound card using the following:

![image](https://github.com/user-attachments/assets/406bcf28-b1a9-4e39-b5ed-47c96827a96f)



we can control the speakers from the following screen by pressing the `m` key while moving around the available controls (like Master, Headphone and speaker)

![image](https://github.com/user-attachments/assets/65cac4ae-0935-4f00-a380-0aab2caeb435)


### Save the alsa settings

To save the alsa settings as they are created by alsamixer:
```
sudo alsactl store
```
which will create the following configuration file `~/.config/asound.state`

### Reload alsa settings upon booting:

Create the following file: `~/.config/autostart/alsasettings.desktop`

with the following content:

```
[Desktop Entry]
Type=Application
Terminal=false
Name=alsarestore
Exec=alsactl --file ~/.config/asound.state restore

```


See [also](https://wiki.archlinux.org/title/Advanced_Linux_Sound_Architecture#Unmute_with_amixer) 
[and this] (https://ubuntu-mate.community/t/storing-alsamixer-settings/16953)