## MacOS

## Windows

### Error running setup script

Error message:

```
.\windows\setup.ps1 : File ... cannot be loaded because running scripts is disabled on this system.
```

![Powershell Error](https://imgur.com/49bFr2y)

Solution:

Open a PowerShell as Admin window and run this command and press `A` when prompted to enable PowerShell scripts:

```powershell
Set-ExecutionPolicy RemoteSigned
```

### WSL 2 Installation Is Incomplete

Error:

When installing and starting Docker, a window appears with **WSL 2 Installation Is Incomplete**.

![WSL 2 Installation Is  Incomplete](https://imgur.com/rDQ5VrH)

### Virtualization Must Be Enabled

![Virtualization Must Be Enabled](https://imgur.com/0LoZbqE)