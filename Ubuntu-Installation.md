***BEFORE YOU CONTINUE***
**When you restart your computer you will be prompted to hit `esc` and then boot into your Ubuntu Live USB. Select the `Try Ubuntu` option if you want to be able to access the internet to bring up this guide on your chromebook while you are installing.**

Turn off your chromebook and boot into your Ubuntu Live USB, select the `Try Ubuntu` option. It can take a while for the Live USB to load after this, so just give it some time.

**NOTE: The trackpad will not work during install, it will be much easier to use an external mouse. If you don’t have a mouse you will still be able to navigate without one. Here are the controls you need to know:**

SEARCH KEY: Opens up the application search, type in the name of an application, hit tab, select it with the arrow keys and hit enter.

TAB KEY: Switches between fields, you can use this to navigate the installer, and also navigate web pages.

SHIFT+TAB: Same as TAB KEY, but navigates in the opposite direction.

SPACE: Opens drop down menus in the installer.
ARROW KEYS: Select options within a field.

ENTER: Confirm a selection (use this on on `continue` and `ok` selections)

ALT+D: Selects the search bar in Firefox and allows you to type an address or a google search. (helpful if you are trying to pull up this guide).

ALT+TAB: Switches between windows. (Also useful for switching between the installer and this guide).

## 1.1 Installation
Start the installer.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-19-41.png)
Click ‘Continue’ on the bottom right.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-20-09.png)
Make sure you have enough space on the drive, and enough battery power. The process will take around thirty minutes, if your battery is anywhere close to dying PLUG IT IN, you will save yourself a lot of trouble. Having internet at this step is not required. If everything looks fine, hit ‘continue’ on the bottom right.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-20-41.png)
Select `Something else` on the bottom left of the page and then click `continue` on the bottom right.


THESE STEPS ARE CRUCIAL!! Follow them completely, or you will not have a booting system!!!


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-21-12.png)
The first option you see should be `/dev/mmcblk0` this is your SSD(eMMC). Select this drive, as shown in the picture, and click 	`New Partition Table` near the bottom right of the window. This will allow you to create new partitions for the drive.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-21-45.png)
You should see this window, click `Continue` on it.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-22-00.png)
![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-22-45.png)
Your window will now update to look like this. Notice that it says `free space` under `/dev/mmcblk0.
Select `free space` under `/dev/mmcblk0` and then click the `+` sign located near the bottom left of the window.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2015-20-13.png)              
Fill out the form exactly as I have it set here. Remember, if you don’t have a mouse, use the `tab` key to move between fields, the `arrow` keys to select options in field, and the `space` key to open up a dropdown menu. When everything looks right, click `ok`.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-26-33.png)  
You should now see a new entry under `free space` that has the type `swap`.
 

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-26-49.png)  
Select `free space` once again and then click the `+` button near the bottom left of the window.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-28-01.png)  
You should now see this window, the `size` field will be filled automatically, you won’t need to change this. Fill out the the rest of the form exactly as it appears in the image. The mount point should be `/` don’t be confused by my cursor in the image. When everything looks right, click `ok`.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-28-29.png)  
You should now see a new entry that has the type `ext4` and the Mount point `/`.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-34-39.png)  
Now select the partition on your USB that you created for booting earlier. Click the `change` button near the bottom left.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-35-05.png)  
Again, the `size` field should be filled in automatically. Change the rest of the fields to match the image. When everything looks right click `ok`.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-36-08.png)  
The partition that you want to boot from should now have the Type `ext4` and the Mount point `/boot`.


![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/install/Screenshot%20from%202015-08-03%2014-36-25.png)  
You should now move to the bottom of the window where it says `Device for boot loader installation:` Enter the drop down menu and select the partition that you just marked for boot.

When you have completed these steps, click `Install Now`on the bottom right of the window. Click `continue` when prompted and continue the installation as normal.

When the installation is finished, turn off your Chromebook and turn it back on. Press `Escape` when prompted and select your newly created boot disk. You should now be able to boot into Ubuntu!! :)

## 3.2 Configuration
When Ubuntu is booted up and you are signed in search for `update` and start the updater, when all updates are installed press ctrl+alt+t to open a terminal and enter the following commands separately:

    wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.1.1-unstable/linux-headers-4.1.1-040101_4.1.1-040101.201507030635_all.deb

    wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.1.1-unstable/linux-headers-4.1.1-040101-generic_4.1.1-040101.201507030635_amd64.deb

    wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.1.1-unstable/linux-image-4.1.1-040101-generic_4.1.1-040101.201507030635_amd64.deb

    sudo dpkg -i linux-headers-4.1.1*.deb linux-image-4.1.1*.deb

now enter
    sudo poweroff

To turn off your Linux Laptop, when you boot back up your track pad will now be working.

You have completed the guide and should have a functioning Ubuntu installation installed! Good job!!:)