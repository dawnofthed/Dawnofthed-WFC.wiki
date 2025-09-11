Note: (These servers are undergoing testing to verify you can access the servers.)


type both the windows key and the R key and enter this path... 
%SystemRoot%\system32\drivers\etc\hosts
------------------------------------------
Every participating Dolphin client has to complete the following steps to be able to join Dawnofthed WFC.

First up, every client systems needs the correct DNS records to be able to connect to the "fake" Nintendo WFC server. These can be provided by adding them to the hosts file of each client. You can also use the "client_dns_modifier" script, which can be run as is within a Python environment or by using the provided executable.

If you'd like, you can use PyInstaller to create your own executable: pyinstaller --uac-admin --onefile --console client_dns_modifier.py

Redirecting servers to dawnofthed WFC!

(remove the txt extension before inserting.)

replace the hosts file contents using this.

Keep in mind the IP address is hosted by the official servers by dawnofthed Wi-Fi Connection. to selfhost your own server, replace all ip's with your radmin ipv4 and not your real private or public IP.

Download radmin. you must have this active to join or host lobbies.
https://www.radmin-vpn.com/

[hosts.txt](https://github.com/user-attachments/files/22284896/hosts.txt)







--------------------------------------------
next setup your bootmii Nand files in a physical wii. you must have a softmodded wii to continue.
create a backup of your nand, in bootmii. you can use ether a gamecube controller or the power to navigate
and reset to select.

Setup these 3 files here in \Dolphin Emulator\Wii

clientca.pem
clientcakey.pem
rootca.pem
---------------------------------------------
code here!
[Nossl.txt](https://github.com/user-attachments/files/22284902/Nossl.txt)


Add the gecko code in dolphin game config, also make sure cheats are enabled in config.

Download Radmin VPN and join this network

Network Name: dawnofthed WFC 3.0
Password: dawn65