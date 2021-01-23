## General Issues

### error creating container: container name already in use

Problem:

The environment was not shut down properly and you cannot restart the container. This seems to be an issue with only
versions before `v0.0.10-beta`.

```
error creating container: Error response from daemon: Conflict. The container name "/csci104" is already in use by container
```

Solution:

Shutdown the environment, remove the unused conflicting container(s) and start again.

```
docker stop csci104
docker system prune -f
ch start csci104
```


## MacOS

### ch command not found in new Terminals

Problem: 

After running the `./unix/setup.sh` script, you have to run `source ~/.bashrc` or `source ~/.zshrc` to use `ch`.

Solution:

This was a bug in the script that has since been fixed to use the [standard Unix shell startup file](http://hayne.net/MacDev/Notes/unixFAQ.html#shellStartup) `~/.profile`. Please run `git pull` in the repo and re-run `./unix/setup.sh`.




## Windows

### Error running setup script

Error message:

```
.\windows\setup.ps1 : File ... cannot be loaded because running scripts is disabled on this system.
```

<img src="https://i.imgur.com/49bFr2y.png" width="700px" alt="Powershell Error"/>

**Solution:**

Open a PowerShell as Admin window and run this command and press `A` when prompted to enable PowerShell scripts:

```powershell
Set-ExecutionPolicy RemoteSigned
```

### WSL 2 Installation Is Incomplete

Error:

When installing and starting Docker, a window appears with **WSL 2 Installation Is Incomplete**.

<img src="https://i.imgur.com/rDQ5VrH.png" width="500px" alt="WSL 2 Installation Is Incomplete"/>


**Solution:**

Follow the link in the prompt: [https://aka.ms/wsl2kernel](https://aka.ms/wsl2kernel)

Follow instructions in the Microsoft Docs. Make sure you read them carefully and restart your computer for changes to take effect.

### BIOS Virtualization Must Be Enabled

Error:

<img src="https://i.imgur.com/0LoZbqE.png" width="500px" alt="Virtualization Must Be Enabled"/>

**Solution:**

You must enable Virtualization on your motherboard settings (BIOS). For example, if you have an ASUS motherboard/laptop, you can refer to this page [Enabling ASUS Virtualization](https://www.asus.com/support/FAQ/1038245/). Different brands have different configuration pages and you may need to search similar things for customization.

FYI. If you need to enter BIOS, save current status and reboot your computer following this tutorial [Enter ASUS BIOS](https://www.asus.com/support/FAQ/1013015/). Again, you may need customized ways for a different brand of computer.

### Other Virtualization Error

Ensure you have Hyper-V enabled on your Windows Features. [This quick start](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v) lists several way to do this. A quick way to check is opening Windows Features by pressing the Windows key and searching for "Features". Make sure `Hyper-V Management Tools` is checked.

<img src="https://i.imgur.com/sr5OEec.png" width="500px" alt="Windows Features HyperV"/>

If you are having issues starting Docker and do not see the Hyper-V option in Windows Features, you may be running Windows 10 Home Edition and will need to upgrade to Windows 10 Pro, Enterprise, or Education (Build 15063 or later). 

If you are using Windows 10 Home, you can obtain a "free" license for Windows 10 Education [here](https://viterbiit.usc.edu/services/hardware-software/microsoft-imagine-downloads/).