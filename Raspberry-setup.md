Setup
Format the SD card in FAT32
Download NOOBS, and copy all files in the zip to the SD card. It’s the easiest way to install Ubuntu Mate or Raspbian, but we can use Chromium too. 
PD: At present, all OS are 32 bits.
Put the SD in the RBpi, connect the keyboard, mouse, display and supply. If the RBpi has bluetooth, we can configure it to use a wireless keyboard and mouse from now.


Install arduino IDE
Alternatively, open Chrome on your Raspberry Pi, head to magpi.cc/2tPw8ht, and click the Linux ARM link under ‘Download the IDE’. Extract the file to your /opt directory , then open a Terminal and run the install.sh script to install.
cd Downloads/
tar -xf arduino-1.8.3-linuxarm.tar.xz
sudo mv arduino-1.8.3 /opt
sudo /opt/arduino-1.8.3/install.sh



Install opencv



https://hackernoon.com/raspberry-pi-headless-install-462ccabd75d0



Password
Your username and password are used for numerous things, including SSHing into your Pi from another machine. It is recommended that you change these defaults for security reasons. 
Username: pi
Password: raspberry







To change password, use “sudo passwd” command.

If raspbian freezes, disconnect usbs and HDMi can help. Disconnect supply could corrupt system files. Use ctrl+alt+f1 to switch to kernel, and use sudo reboot. To return to GUI, use ctrl+alt+f7




[Read only!](https://learn.adafruit.com/read-only-raspberry-pi/overview)



https://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/
install i2c tools to know the devices address
sudo apt-get install i2c-tools
        Install smbus to use i2c pins and reboot
apt-get install python-smbus

[raspberry fan gpios initialization](https://hackernoon.com/how-to-control-a-fan-to-cool-the-cpu-of-your-raspberrypi-3313b6e7f92c)
