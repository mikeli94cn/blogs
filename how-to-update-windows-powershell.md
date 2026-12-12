You can install **PowerShell 7.x** on Windows 10 or Windows 11 without removing Windows PowerShell 5.1.

Unlike a normal software upgrade, PowerShell 7 is installed **side by side** with Windows PowerShell 5.1. Both versions can coexist on the same computer.

| Feature | Windows PowerShell 5.1 | PowerShell 7.x |
|---|---|---|
| Executable | `powershell.exe` | `pwsh.exe` |
| Runtime | .NET Framework | Modern .NET |
| Platforms | Windows only | Windows, Linux, macOS |
| Development | Legacy maintenance | Active development |
| Installation | Built into Windows | Installed separately |
| Installation directory | `C:\Windows\System32\WindowsPowerShell\v1.0` | `C:\Program Files\PowerShell\7` |

## 1. Install PowerShell 7 using winget (recommended)

Open your existing Windows PowerShell 5.1 as Administrator.

First, check whether `winget` is available:

```powershell
winget --version
```

Then install the stable version of PowerShell 7:

```powershell
winget install --id Microsoft.PowerShell --source winget
```

After installation, close and reopen your terminal.

Start PowerShell 7:

```powershell
pwsh
```

Verify the version:

```powershell
$PSVersionTable
```

The `PSVersion` should now display `7.x.x`, and `PSEdition` should display `Core`.

## 2. Alternative: Install using an MSI installer

If `winget` is unavailable or the installation fails, you can manually download PowerShell from GitHub.

Official download page: [PowerShell GitHub Releases](https://github.com/PowerShell/PowerShell/releases/latest?utm_source=chatgpt.com)

For your Lenovo ThinkPad T470, choose the **Windows x64 MSI installer**, which has a filename similar to:

```text
PowerShell-7.6.6-win-x64.msi
```

Microsoft's installation documentation currently lists PowerShell 7.6.6. [Microsoft Learn](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows?view=powershell-7.6\&utm_source=chatgpt.com)

During installation, I recommend enabling the following options:

- Add PowerShell to PATH Environment Variable.
- Register Windows Event Logging Manifest.
- Enable updating PowerShell through Microsoft Update.
- Use Microsoft Update when checking for updates.

After installation, search for **PowerShell 7** in the Windows Start menu.

## 3. Set PowerShell 7 as your default terminal

I recommend using **Windows Terminal** rather than the traditional Windows PowerShell console.

Install Windows Terminal if you haven't already:

```powershell
winget install --id Microsoft.WindowsTerminal -e
```

Then:

1. Open Windows Terminal.
2. Press `Ctrl + ,` to open Settings.
3. Select **Startup**.
4. Find **Default profile**.
5. Select **PowerShell** (the PowerShell 7 profile, not Windows PowerShell).
6. Click **Save**.

Now Windows Terminal will launch PowerShell 7 by default.

## 4. Update PowerShell 7 in the future

Check the installed version:

```powershell
pwsh --version
```

Check the available version:

```powershell
winget show --id Microsoft.PowerShell
```

Upgrade PowerShell:

```powershell
winget upgrade --id Microsoft.PowerShell
```

You no longer need to manually download an installer every time a new version is released.

## 5. Switch between PowerShell 5.1 and PowerShell 7

You can freely switch between both versions.

Launch PowerShell 7:

```powershell
pwsh
```

Launch Windows PowerShell 5.1:

```powershell
powershell
```

Exit the current shell:

```powershell
exit
```

Check the executable locations:

```powershell
where.exe pwsh
where.exe powershell
```

## 6. Check PowerShell configuration files

PowerShell 5.1 and PowerShell 7 use different user profile directories.

| Configuration | Default directory |
|---|---|
| PowerShell 5.1 | `~/Documents/WindowsPowerShell/` |
| PowerShell 7 | `~/Documents/PowerShell/` |

Check your current profile path:

```powershell
$PROFILE
```

Create a profile if it does not exist:

```powershell
if (!(Test-Path $PROFILE)) {
    New-Item -ItemType File -Path $PROFILE -Force
}
```

Edit the profile:

```powershell
notepad $PROFILE
```

This is similar to configuring `.bashrc` on Ubuntu or Debian. You can use it to define aliases, environment variables, functions and terminal customizations.

## 7. My recommendation for your development environment

Since you are working with Java development, Docker, Git, AI coding tools and system automation, I recommend the following Windows terminal environment:

| Component | Recommended software |
|---|---|
| Terminal emulator | Windows Terminal |
| Primary shell | PowerShell 7.x |
| Legacy shell | Windows PowerShell 5.1 |
| Linux environment | WSL2 |
| Package manager | WinGet |
| Version control | Git |
| Prompt customization | Oh My Posh |
| Command completion | PSReadLine |
| Terminal file icons | Terminal-Icons |
| Fuzzy search | fzf |

**Keep Windows PowerShell 5.1 installed** for backward compatibility with older Windows administration scripts and modules, but use PowerShell 7 for your daily development and new automation scripts.

Official documentation: [Microsoft – Installing PowerShell on Windows](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows?view=powershell-7.6&utm_source=chatgpt.com).
