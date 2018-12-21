Setup
Format the SD card in FAT32
Download NOOBS, and copy all files in the zip to the SD card. It’s the easiest way to install Ubuntu Mate or Raspbian, but we can use Chromium too. 
PD: At present, all OS are 32 bits.
Put the SD in the RBpi, connect the keyboard, mouse, display and supply. If the RBpi has bluetooth, we can configure it to use a wireless keyboard and mouse from now.
Install arduino IDE
Install opencv: with the correct python and opencv version. Use make and not make -j4. Is slower but prevents errors. And use ssh and not GUI!!!
https://hackernoon.com/raspberry-pi-headless-install-462ccabd75d0
Password
Your username and password are used for numerous things, including SSHing into your Pi from another machine. It is recommended that you change these defaults for security reasons. 
Username: pi
Password: raspberry

To change password, use “sudo passwd” command.

If raspbian freezes, disconnect usbs and HDMi can help. Disconnect supply could corrupt system files. Use ctrl+alt+f1 to switch to kernel, and use sudo reboot. To return to GUI, use ctrl+alt+f7



IP static and SSH    https://www.prometec.net/raspberry-pi-ip-estatica/

https://www.raspberrypi.org/documentation/remote-access/ssh/unix.md
https://www.raspberrypi.org/documentation/remote-access/ssh/

We have to enable ssh in ifconfigidsf2    

Right click on wifi-wire network and open settings
    We can use GUI programs with -Y    

To remove ip host <man in the middle error>
ssh-keygen -R 192.168.3.10




VNC
    https://www.prometec.net/rpi-acceso-remoto-grafico/
https://www.raspberrypi.org/documentation/remote-access/vnc/
Don’t use :1 when raspberry uses desktop interface, it will appear a grey screen. Use :2 
Compartir ficheros 
https://www.atareao.es/tutorial/raspberry-pi-primeros-pasos/compartir-archivos-mediante-sftp-y-sshfs/
we can drag a folder of pi on the terminal to know the path and use cd.

