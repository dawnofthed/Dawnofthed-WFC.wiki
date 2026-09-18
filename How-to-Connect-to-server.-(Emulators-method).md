


type both the windows key and the R key and enter this path... 
%SystemRoot%\system32\drivers\etc\hosts
------------------------------------------
Every participating Dolphin client has to complete the following steps to be able to join Dawnofthed WFC.

First up, every client systems needs the correct DNS records to be able to connect to the "fake" Nintendo WFC server. These can be provided by adding them to the hosts file of each client. You can also use the "client_dns_modifier" script, which can be run as is within a Python environment or by using the provided executable.

If you'd like, you can use PyInstaller to create your own executable: pyinstaller --uac-admin --onefile --console client_dns_modifier.py

Redirecting servers to dawnofthed WFC!

(remove the txt extension before inserting.)

replace the hosts file contents using this. (Make sure to remove the .txt file extension.)

Keep in mind the IP address is hosted by the official servers by dawnofthed Wi-Fi Connection. to selfhost your own server, replace all ip's with your radmin ipv4 and not your real private or public IP.

No vpn Required on our official servers but if you want to host your own easy, we recommend radmin vpn.
[hosts.txt](https://github.com/user-attachments/files/32362803/hosts.txt)










--------------------------------------------
next setup your bootmii Nand files in a physical wii. you must have a softmodded wii to continue.
create a backup of your nand, in bootmii. you can use ether a gamecube controller or the power to navigate
and reset to select.

Setup these 3 files here in \Dolphin Emulator\Wii

clientca.pem
clientcakey.pem
rootca.pem

UPDATE:Dawnofthed WFC is confirmed to not require a nand backup at the current moment of testing, but some servers other than dawnofthed WFC might..

---------------------------------------------
code here!
[Nossl.txt](https://github.com/user-attachments/files/22284902/Nossl.txt)


Add the gecko code in dolphin game config, also make sure cheats are enabled in config.

Server IP 172.8.199.18