## MacOS

## Windows

### Error running setup script

Error message:

```
.\windows\setup.ps1 : File ... cannot be loaded because running scripts is disabled on this system.
```

<img src="https://i.imgur.com/49bFr2y.png" width="700px" alt="Powershell Error"/>

Solution:

Open a PowerShell as Admin window and run this command and press `A` when prompted to enable PowerShell scripts:

```powershell
Set-ExecutionPolicy RemoteSigned
```

### WSL 2 Installation Is Incomplete

Error:

When installing and starting Docker, a window appears with **WSL 2 Installation Is Incomplete**.

<img src="https://i.imgur.com/rDQ5VrH.png" width="500px" alt="WSL 2 Installation Is Incomplete"/>


Solution:

Follow the link in the prompt: [https://aka.ms/wsl2kernel](https://aka.ms/wsl2kernel)

Follow instructions in the Microsoft Docs. Make sure you read them carefully and restart your computer for changes to take effect.

### Virtualization Must Be Enabled

<img src="https://i.imgur.com/0LoZbqE.png" width="500px" alt="Virtualization Must Be Enabled"/>