The most useful utility when it comes to sound in arch is `alsamixer` which can be installed as follows:
```
sudo pacman -S alsa-utils
```

Using alsamixer after selecting the sound card using the following:

![image](https://github.com/user-attachments/assets/406bcf28-b1a9-4e39-b5ed-47c96827a96f)



we can control the speakers from the following screen by pressing the `m` key while moving around the available controls (like Master, Headphone and speaker)

![image](https://github.com/user-attachments/assets/65cac4ae-0935-4f00-a380-0aab2caeb435)




Also we can unmute a sound card from the command line:

```
amixer sset Master unmute

```

See [also](https://wiki.archlinux.org/title/Advanced_Linux_Sound_Architecture#Unmute_with_amixer) 