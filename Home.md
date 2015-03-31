Welcome to the cb-mintxfce wiki!

Howto crunchbang Linux Mint Xfce Edition.

Download and unzip all files

* Do `chmod +x crunchbangmint.sh` and run `./crunchbangmint.sh` in terminal

The script does the following steps for you: 
* Copy the cb Pipemenus to /usr/local/bin/ `sudo cp cb* /usr/local/bin/` and make them executable `sudo chmod +x /usr/local/bin/cb*`

*  Make the folder openbox `sudo mkdir ~/.config/openbox/` then copy the files into it.

* Copy menu.xml rc.xml and autostart to ~/.config/openbox/ `sudo cp menu.xml rc.xml autostart ~/.config/openbox/`

* Logout and make Openbox your DE and log in again.

