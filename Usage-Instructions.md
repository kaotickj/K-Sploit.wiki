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

- Choose Option 1 to load the listeners menu to craft and quickly deploy Metasploit listeners. Choose from Windows x86/x64, Linux x86/x64, Mac/OSX, and Android listeners.

![KSploit Listeners](https://kdgwebsolutions.com/assets/img/listeners-splash.png)

- Press `enter` to continue

![KSploit Listeners Menu](https://kdgwebsolutions.com/assets/img/listeners-menu-1.png)

### Windows Meterpreter Reverse TCP Listener

- Press `1` to craft and deploy a Windows x64 Meterpreter Reverse TCP listener

- Enter the attacker ip (probably one of the 'current adapter address(es)' shown on screen)

![KSploit Listeners Menu Windows](https://kdgwebsolutions.com/assets/img/listeners-menu-windows.png)

- Enter the port to listen on (i.e. `4444`)

![KSploit Listeners Menu Windows Port](https://kdgwebsolutions.com/assets/img/listeners-menu-windows-port.png)

- KSploit will create and save the listener script and then deploy the listener in msfconsole

![KSploit Listeners Menu Windows Listening](https://kdgwebsolutions.com/assets/img/listeners-menu-windows-listening.png)

### Linux Meterpreter Reverse TCP Listener
- Press `2` to craft and deploy a Linux x64 Meterpreter Reverse TCP listener
- Enter the attacker ip (probably one of the 'current adapter address(es)' shown on screen)

![KSploit Listeners Menu Linux](https://kdgwebsolutions.com/assets/img/listeners-menu-2.png)

- Enter the port to listen on (i.e. `4444`)

![KSploit Listeners Menu Linux Port](https://kdgwebsolutions.com/assets/img/listeners-menu-linux-port.png)

- KSploit will create and save the listener script and then deploy the listener in msfconsole

![KSploit Listeners Menu Linux Listening](https://kdgwebsolutions.com/assets/img/listeners-menu-linux-listening.png)

### OSX Reverse TCP Listener
- Press `3` to craft and deploy an OSX Meterpreter Reverse TCP listener
- Enter the attacker ip (probably one of the 'current adapter address(es)' shown on screen)

![KSploit Listeners Menu OSX](https://kdgwebsolutions.com/assets/img/listeners-menu-3.png)

- Enter the port to listen on (i.e. `4444`)

![KSploit Listeners Menu OSX Port](https://kdgwebsolutions.com/assets/img/listeners-menu-osx-port.png)

- KSploit will create and save the listener script and then deploy the listener in msfconsole

![KSploit Listeners Menu OSX Listening](https://kdgwebsolutions.com/assets/img/listeners-menu-osx-listening.png)

### Android Reverse TCP Listener
- Press `4` to craft and deploy a Android Reverse TCP listener
- Enter the attacker ip (probably one of the 'current adapter address(es)' shown on screen)

![KSploit Listeners Menu Android](https://kdgwebsolutions.com/assets/img/listeners-menu-4.png)

- Enter the port to listen on (i.e. `4444`)

![KSploit Listeners Menu Android Port](https://kdgwebsolutions.com/assets/img/listeners-menu-android-port.png)

- KSploit will create and save the listener script and then deploy the listener in msfconsole

![KSploit Listeners Menu Android Listening](https://kdgwebsolutions.com/assets/img/listeners-menu-android-listening.png)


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
> Instead, please use PayloadForge: https://github.com/kaotickj/PayloadForge
>
> #######################################################
***
