Turn off the Kali box and spam Spacebar when it is rebooting to bring up the kali gui

Hover over Kali GNU/Linux and press 'E'

Add ```single init=/bin/bash``` within the boot sequence and press 'Ctrl+X'

It should open a root terminal and a few commands must be added before the terminal is able to be used
image, remount the home drive, with ```mount -rw -o remount /``` and now you can use passwd to reset route password

After commands are ran, run ```sync``` and ```umount``` / and powercycle the Kali Box

