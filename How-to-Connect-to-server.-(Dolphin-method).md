Note: (These servers are undergoing testing to verify you can access the servers.)


type both the windows key and the R key and enter this path... 
%SystemRoot%\system32\drivers\etc\hosts
------------------------------------------
Every participating Dolphin client has to complete the following steps to be able to join Dawnofthed WFC.

First up, every client systems needs the correct DNS records to be able to connect to the "fake" Nintendo WFC server. These can be provided by adding them to the hosts file of each client. You can also use the "client_dns_modifier" script, which can be run as is within a Python environment or by using the provided executable.

If you'd like, you can use PyInstaller to create your own executable: pyinstaller --uac-admin --onefile --console client_dns_modifier.py

Redirecting servers to dawnofthed WFC!

replace the hosts file contents using this.
26.241.182.152        gamestats.gs.nintendowifi.net
26.241.182.152        gamestats2.gs.nintendowifi.net
26.241.182.152        gpcm.gs.nintendowifi.net
26.241.182.152        gpsp.gs.nintendowifi.net
26.241.182.152        mariokartwii.available.gs.nintendowifi.net
26.241.182.152        mariokartwii.gamestats.gs.nintendowifi.net
26.241.182.152        mariokartwii.gamestats2.gs.nintendowifi.net
26.241.182.152        mariokartwii.master.gs.nintendowifi.net
26.241.182.152        mariokartwii.ms19.gs.nintendowifi.net
26.241.182.152        mariokartwii.natneg1.gs.nintendowifi.net
26.241.182.152        mariokartwii.natneg2.gs.nintendowifi.net
26.241.182.152        mariokartwii.natneg3.gs.nintendowifi.net
26.241.182.152        mariokartwii.sake.gs.nintendowifi.net
26.241.182.152        naswii.nintendowifi.net
26.241.182.152        nas.nintendowifi.net
26.241.182.152        nintendowifi.net
26.241.182.152        wiimmfi.de

--------------------------------------------
next setup your bootmii Nand files in a physical wii. you must have a softmodded wii to continue.
create a backup of your nand, in bootmii. you can use ether a gamecube controller or the power to navigate
and reset to select.

Setup these 3 files here in \Dolphin Emulator\Wii

clientca.pem
clientcakey.pem
rootca.pem
---------------------------------------------
NoSSL code here!



Add the gecko code in dolphin game config, also make sure cheats are enabled in config.

c0000000 0000001d
3c004e80 60000020
900f0000 3d208000
3d00817f 61292fff
6108ffef 480000bc
89690001 2f8b0068
40be00ac 89690002
2f8b0074 40be00a0
89690003 2f8b0074
40be0094 89690004
2f8b0070 40be0088
89690005 2f8b0073
40be007c 89690006
2f8b003a 40be0070
89690007 2f8b002f
40be0064 89690008
2f8b002f 40be0058
89690009 2f8b0000
419e004c 7d2a4b78
39600000 48000008
396b0001 8cea0001
2f870000 409efff4
38cbfffd 38e90005
39400000 39290006
7cc903a6 48000010
7cc950ae 7cc751ae
394a0001 4200fff4
7c005a14 7c090378
38090001 7f804040
409dff40 4e800020
f0000000 00000000

If you get any error code besides 20100, it's likely you did connect but failed to join the server.

more info soon...
