# Payloads
- From the main menu, press `2` to load the Payloads Menu to quickly and easily craft metasploit payloads for a wide variety of targets (options for meterpreter, windows x86/x64, linux x86/x64, mac/osx, android, and python).  

- Press `enter` to continue.

![KSploit Payloads Splash Screen](https://kdgwebsolutions.com/assets/img/payloads-splash.png)

- Choose an option from the Payloads Menu :
1. Windows Payloads - Choose [Option 1](#Windows-Payloads) for Meterpreter payloads (exe) for Windows x86 and x64
2. Linux Payloads - Choose [Option 2](#Linux-Payloads) for Meterpreter payloads (elf) for Linux x86 and x64
3. Mac/OSX Reverse TCP - Choose [Option 3](#Mac-OSX-Payloads) for Meterpreter payload (macho) for Mac/OSX
4. Android Meterpreter Reverse TCP - Choose [Option 4](#Android-Payloads) for Meterpreter payload (apk) for Android
5. Unix Reverse Python - Choose [Option 5](#Python-Payloads) for Meterpreter payload (python) for systems running python

![KSploit Payloads Menu](https://kdgwebsolutions.com/assets/img/payloads-menu.png)

## Windows Payloads
- From the Main Payloads Menu, press `1` to load the Windows Payloads Menu.
- Press `enter` to continue.

![KSploit Windows Payloads Menu](https://kdgwebsolutions.com/assets/img/payloads-windows-splash.png)


You are presented with options:
1. Windows x86 Meterpreter Reverse TCP - (Rarely Encountered) Choose [Option 1](#Windows-x86-Meterpreter-Reverse-TCP-Payload) to craft a windows x86 (32 bit) meterpreter reverse tcp payload.
2. Windows x64 Meterpreter Reverse TCP - (Most Modern Windows Systems) Choose [Option 2](#Windows-x64-Meterpreter-Reverse-TCP-Payload) to craft a windows x64 (64 bit) meterpreter reverse tcp payload.

![KSploit Windows Payloads Menu](https://kdgwebsolutions.com/assets/img/payloads-windows-menu-1.png)

### Windows x86 Meterpreter Reverse TCP Payload

- From the Windows Payloads Menu, choose option `1` to craft a windows x86 (32 bit) meterpreter reverse tcp payload.
- Enter the attacker ip address (probably in the "current adapter addresses" displayed on your screen)
 
![KSploit Windows x86 Payload](https://kdgwebsolutions.com/assets/img/payloads-windows-menu-1-1.png)

- Enter the target port on the attacker machine, i.e.: `4444`

![KSploit Windows x86 Payload Port](https://kdgwebsolutions.com/assets/img/payloads-windows-menu-1-1-port.png)

- The script will generate a shikata ga nai encoded windows/meterpreter/reverse_tcp payload and save it as "shell.exe" in the working directory

![KSploit Windows x86 Payload Generated](https://kdgwebsolutions.com/assets/img/payloads-windows-menu-1-1-generated.png)


Use this payload with a [Windows Meterpreter Reverse TCP listener](Listeners#windows-meterpreter-reverse-tcp-listener)


### Windows x64 Meterpreter Reverse TCP Payload
- Choose option `2` to craft a windows x64 (64 bit) meterpreter reverse tcp payload.
- Enter the attacker ip address (probably in the "current adapter addresses" displayed on your screen)

![KSploit Windows x64 Payload](https://kdgwebsolutions.com/assets/img/payloads-windows-menu-1-2.png)

- Enter the target port on the attacker machine, i.e.: `4444`

![KSploit Windows x64 Payload Port](https://kdgwebsolutions.com/assets/img/payloads-windows-menu-1-2-port.png)

- The script will generate a xor encoded windows/x64/meterpreter/reverse_tcp payload and save it as "shell64.exe" in the working directory

![KSploit Windows x64 Payload Generated](https://kdgwebsolutions.com/assets/img/payloads-windows-menu-1-2-generated.png)


Use this payload with a [Windows Meterpreter Reverse TCP listener](Listeners#windows-meterpreter-reverse-tcp-listener)

## Linux Payloads

## Mac-OSX Payloads

## Android Payloads

## Python Payloads
