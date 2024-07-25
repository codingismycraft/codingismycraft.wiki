## Physically Connecting The Monitors 

### Connecting to Desktop

The easier case to connect multiple monitors would be to have a graphics card with multiple 
HDMI - Display Ports (usually this assumes that the installation is held on a desktop).

It is quite common for the graphics card to have a combination of HDMI and display ports; for example
consider the  `Nvidia RTX 4070` 

![image](https://github.com/user-attachments/assets/94286a72-072a-4634-9ea6-5ef87bebed2a)

note that it has one HDMI and three Display Ports thus we will connect one of the monitors using
and HDMI cable and we will also need two more Display Port cables to connect 3 monitors.

### Connecting to laptop

Connecting multiple monitors to a laptop is a bit more tricky.

I have tried several USB-C extension cables with no success in the beginning (due to 
missing or incompatible drivers).  

Finally I discovered the  `StarTech.com 3-Port USB-C Multi-Monitor Adapter` that can seen here:

![image](https://github.com/user-attachments/assets/d2897c0d-3dff-48f4-9600-14d2a5fd96b5)

which allowed me to connect all three monitors using Display Port(s).

## Configuring the display

After you have the monitors connected you must reboot and use the `xrandr` command to list the available monitors.

In my case using a laptop with an NVIDIA card this is what the output looks like:

```
$ xrandr --listmonitors

Monitors: 4
 0: +*DP-1-1-1-2 1920/530x1080/290+1080+0  DP-1-1-1-2
 1: +eDP-1 1280/344x800/193+1080+1080  eDP-1
 2: +DP-1-1-2 1080/530x1920/290+3000+0  DP-1-1-2
 3: +DP-1-1-1-1 1080/530x1920/290+0+0  DP-1-1-1-
```

The 0 indexed monitor which is followed by a `+` is the primary display (build-in laptop monitor) while
the others are the external monitors.






