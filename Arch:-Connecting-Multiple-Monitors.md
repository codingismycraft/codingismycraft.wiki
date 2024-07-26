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

The monitors I am using here are 3  [MSI 23.8" IPS MP243X](https://www.amazon.com/MSI-MP251-24-5-inch-Adaptive-Synch-Mountable/dp/B0CJKVT223/ref=asc_df_B0CJKVT223/?tag=hyprod-20&linkCode=df0&hvadid=692875362841&hvpos=&hvnetw=g&hvrand=17132868734023574948&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9004417&hvtargid=pla-2281435180018&mcid=4952023895b93980906a67d9da7770bd&hvocijid=17132868734023574948-B0CJKVT223-&hvexpln=73&gad_source=1&th=1)



I have tried several USB-C extension cables with no success in the beginning (due to 
missing or incompatible drivers).  

Finally I discovered the  `StarTech.com 3-Port USB-C Multi-Monitor Adapter` that can seen here:

![image](https://github.com/user-attachments/assets/d2897c0d-3dff-48f4-9600-14d2a5fd96b5)

which allowed me to connect all three monitors using Display Port(s).

## Verify that X11 is used

```
$ loginctl
SESSION  UID USER SEAT  LEADER CLASS   TTY  IDLE SINCE
      3 1000 john seat0 1386   user    tty2 no   -    
      4 1000 john -     1402   manager -    no   

$ loginctl show-session 3 -p Type
Type=x11
```

## Verifying connected monitors. 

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


## Configuring using Gnome UI
The simpler way to configure the monitors when using GNOME is by using the `Settings|Displays' UI 
as can be seen here. 

Note that we can select either Join or Mirror, while for this example we have selected `Join`.

![image](https://github.com/user-attachments/assets/750c81e3-4376-4695-9d58-8bcc16b9e728)

Using this UI we can adjust the sequence of the monitors, select the primary display and from this screen
![image](https://github.com/user-attachments/assets/ad62c57f-ec61-4623-9c0a-2979b4583318)

we can select the settings for each individual monitor.

The above configuration looks as follows:

![image](https://github.com/user-attachments/assets/d9f5b54b-8775-460b-b9c6-25d80c2ae6ad)



## Where the config is saved 
The monitor configuration is stored under the `~/.config/monitors.xml`. If you mess up during the configuration 
you can always delete this file and start from the beginning. 

For the above set up it looks as follows:

```
<monitors version="2">
  <configuration>
    <logicalmonitor>
      <x>1080</x>
      <y>1080</y>
      <scale>1</scale>
      <monitor>
        <monitorspec>
          <connector>eDP-1</connector>
          <vendor>AUO</vendor>
          <product>0xd0a2</product>
          <serial>0x00000000</serial>
        </monitorspec>
        <mode>
          <width>1280</width>
          <height>800</height>
          <rate>59.987</rate>
        </mode>
      </monitor>
    </logicalmonitor>
    <logicalmonitor>
      <x>3000</x>
      <y>0</y>
      <scale>1</scale>
      <transform>
        <rotation>left</rotation>
        <flipped>no</flipped>
      </transform>
      <monitor>
        <monitorspec>
          <connector>DP-1-1-2</connector>
          <vendor>MSI</vendor>
          <product>MSI MP243X</product>
          <serial>PB5H404401143</serial>
        </monitorspec>
        <mode>
          <width>1920</width>
          <height>1080</height>
          <rate>99.999</rate>
        </mode>
      </monitor>
    </logicalmonitor>
    <logicalmonitor>
      <x>0</x>
      <y>0</y>
      <scale>1</scale>
      <transform>
        <rotation>left</rotation>
        <flipped>no</flipped>
      </transform>
      <monitor>
        <monitorspec>
          <connector>DP-1-1-1-1</connector>
          <vendor>MSI</vendor>
          <product>MSI MP243X</product>
          <serial>PB5H404401155</serial>
        </monitorspec>
        <mode>
          <width>1920</width>
          <height>1080</height>
          <rate>99.999</rate>
        </mode>
      </monitor>
    </logicalmonitor>
    <logicalmonitor>
      <x>1080</x>
      <y>0</y>
      <scale>1</scale>
      <primary>yes</primary>
      <monitor>
        <monitorspec>
          <connector>DP-1-1-1-2</connector>
          <vendor>MSI</vendor>
          <product>MSI MP243X</product>
          <serial>PB5H404401163</serial>
        </monitorspec>
        <mode>
          <width>1920</width>
          <height>1080</height>
          <rate>99.999</rate>
        </mode>
      </monitor>
    </logicalmonitor>
  </configuration>
</monitors>

```



