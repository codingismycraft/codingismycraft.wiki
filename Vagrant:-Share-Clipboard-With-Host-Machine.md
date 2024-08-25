# Summary

The following are the necessary changes to allow a vagrant based guest machine to
share the host's clipboard:


## Sample of Vagrant File

```

$script = <<SCRIPT
sudo apt update
sudo apt-get purge vim
sudo apt-get autoremove
sudo apt update
sudo apt install xclip -y
sudo apt install vim-gtk3 -y
SCRIPT

Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-22.04"
  config.ssh.forward_agent = true
  config.ssh.forward_x11 = true
  config.vm.provision "shell", inline: $script
  config.vm.provider "virtualbox" do |vb|
    vb.name = "sample-box"
    vb.customize ['modifyvm', :id, '--clipboard', 'bidirectional'] 
  end
end
```

## Make the following changes in virtualbox

![image](https://github.com/user-attachments/assets/066dfdf4-1e7c-40e9-904a-ba7980c0d37e)

## Add the following to the .vimrc 

In the guest machine's `.vimrc` file add the following line:

```
set clipboard=unnamed,unnamedplus
```