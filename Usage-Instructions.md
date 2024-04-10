- [Home](Home)
- [Installation Instructions](Installation)

# Using KSploit
1. YOU MUST HAVE METASPLOIT FRAMEWORK INSTALLED TO USE THIS SCRIPT!!!
   (see https://github.com/rapid7/metasploit-framework for install instructions)

2. If you don't know if you have metasploit installed, run:
```
msfconsole --version
```
You should get a result indicating which msf version is installed: if not, see step 1.

![MSFConsole Version](https://kdgwebsolutions.com/assets/img/msfconsole-version.png)

- Set executable permission on the script (before first run only)
```
chmod +x ksploit.sh
```

- (Optional) Add K-Sploit directory to PATH 
```
echo 'export PATH="$PATH:/path/to/K-Sploit"' >> ~/.bashrc
source ~/.bashrc
```
> Replace `/path/to/K-Sploit` with the actual path to ksploit.sh (i.e., `/home/user/git/K-Sploit`)
>
> if you use a different shell, modify `'.bashrc'` in the commands above accordingly. For example, if you use zsh, `'.bashrc'` should be replaced by `'.zshrc'` in the echo and source commands above.

- Run the script

```
./ksploit.sh
```

![KSploit Main Splash Screen](https://kdgwebsolutions.com/assets/img/ksploit-main-splash.png)

- Press `enter` to continue

![KSploit Main Splash Screen](https://kdgwebsolutions.com/assets/img/ksploit-main-menu.png)


***
## Listeners
- Press `1` to load the listeners menu to craft and quickly deploy metasploit listeners. Choose from Windows x86/x64, Linux x86/x64, Mac/OSX, and Android listeners.

- Press `enter` to continue.

![KSploit Listeners Splash Screen](https://kdgwebsolutions.com/assets/img/listeners-splash.png)

- Choose an option from the Listeners Menu

![KSploit Listeners Menu](https://kdgwebsolutions.com/assets/img/listeners-menu-1.png)

- [Listeners Instructions](Listeners)

***

## Payloads
- Press `2` to load the Payloads Menu to quickly and easily craft metasploit payloads for a wide variety of targets (options for meterpreter, windows x86/x64, linux x86/x64, mac/osx, android, and python).  

- Press `enter` to continue.

![KSploit Payloads Splash Screen](https://kdgwebsolutions.com/assets/img/payloads-splash.png)

- Choose an option from the Payloads Menu

![KSploit Payloads Menu](https://kdgwebsolutions.com/assets/img/payloads-menu.png)



***

> ################################
>
> Everything after this is placeholder text.
>
> ################################


***

## Windows Executable Payload Injection

Use the Windows executable injection menu to inject Metasploit payloads into Windows executables.

### KSploit Mal-exe with Dialog
![Dialog Error](https://kdgwebsolutions.com/assets/img/ksploit-with-dialog.png)

### Consider Dialog Notice
![Dialog Error](https://kdgwebsolutions.com/assets/img/ksploit-no-dialog.png)

Relax, you didn't break it... it's not an error, it's a suggestion. If you would like a graphical interface to select files for injection, install "dialog" (https://pkg.kali.org/pkg/dialog). Otherwise, you can just type the full path to the exe you want to inject (i.e., /home/user/pre-mal-exes/putty.exe) and hit "enter".

## Shells

***
> ######################################################
>
> Please note:
>
> The Shell generation functionality has been removed.
>
> Instead, please use [PayloadForge] (https://github.com/kaotickj/PayloadForge)
>
> #######################################################
***
