## Install vim from source

```
sudo pacman -S vim
 
git clone https://github.com/vim/vim.git
 
cd vim/src
 
./configure --with-features=huge --enable-multibyte --enable-rubyinterp \
--enable-python3interp --with-python-config-dir=/usr/lib/python3.12/config-3.12-x86_64-linux-gnu \
--enable-perlinterp --enable-luainterp --enable-gui=gtk2 --enable-cscope \
--prefix=/usr
 
sudo make install
```

## Use X11 instead of Wayland

```
 /etc/gdm/custom.conf file and uncomment the following line:

#WaylandEnable=false
```

## Map Caps Lock to Escape

Use the `gnome-tweaks` utility.

## Install tmux

```
sudo pacman -S tmux
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

