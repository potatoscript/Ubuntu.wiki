# home

* [Install WSL](#Install-WSL)
* [Download Ubuntu](#Download-Ubuntu)
* [Configure Ubuntu](#Configure-Ubuntu)
* [Install package](#Install-package)
* [Customizing Terminal Preview](#Customizing-Terminal)

### Install-WSL
1. Search for Windows PowerShell in your Windows search bar, then select Run as administrator.
2. At the command prompt type: `wsl --install`
3. restart your computer.

[home](#home)
### Download-Ubuntu
1. opening the Microsoft store app and searching for Ubuntu.
2. download it
```
There is a single command that will install both WSL and Ubuntu at the same time.
wsl --install -d ubuntu
```

[home](#home)
### Configure-Ubuntu
1. `sudo apt update`
2. `sudo apt upgrade`

[home](#home)
### Install-package
1. Use how to install [bpython](https://pypi.org/project/bpython/), a simple python interpreter as example
2. `sudo apt update` To check that you have the latest package lists
3. `sudo apt install bpython` 
4. `bpython` to run the package

[home](#home)
### Customizing-Terminal
1. installing Windows Terminal Preview to get the most user-friendly setup. You can find it in the [Microsoft Store](https://www.microsoft.com/en-us/p/windows-terminal-preview/9n8g5rfz9xk3?activetab=pivot:overviewtab).
2. Windows Terminal allows you to open multiple Terminal instances as tabs, so you can have PowerShell running alongside Ubuntu. It also includes a number of customisation options.





