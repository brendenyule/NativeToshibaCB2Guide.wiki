## 1.1 Installing Crouton
Download this file: https://goo.gl/fd3zc

press `ctrl+alt+t` to open a terminal.

type `shell` and hit enter.

Now enter:

    sudo sh ~/Downloads/crouton -t xfce
To download Crouton. Enter a username and password when prompted.

When installation is completed, enter your crouton by entering:

    sudo startxfce4
and enter your password when prompted. 

## 1.2 GParted
When you enter Crouton press ctrl+alt+t to open up a terminal. Enter:
    sudo apt-get install gparted
Your password will be the same one you just created.

when installation is complete enter:
    sudo gparted
to start gparted.
![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2016-26-36.png)  
You should see a window similar to this. Click the drop down menu on the top right, and select the drive which you want to install everything on. Make sure it is the right one, an easy way to tell is by size.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-08-09.png)  
You should see a window listing all the partitions on the drive. Right click each listing(partition) here, and click ‘delete’. 

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-08-54.png)  
You should now see a window very similar to this. `File System` should be listed as `unallocated`, and you should no longer see any partitions.

Right click the unallocated space(highlighted in the image) and click `new`

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-10-22.png)  
This partition will eventually be your `boot` partition. Copy the form exactly as it is here. when everything looks right click `add`.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-11-12.png)  
You should now see a screen similar to this one. The fields for `New Partition #1` should match the image.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-11-02.png)  
Select `unallocated` (highlighted in the image) again, right click it and click `new`.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-11-45.png)  
You should see this window. All of the default values should be fine, you only need to enter a label. I chose `ubuntu` so it is easier to identify each partition.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-12-03.png)  
You should now only see the two partitions you were working on. Click the `green check mark` near the top center of the window.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-12-19.png)  
Click `Apply`.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-12-29.png)  
You will see a progress bar letting you know that everything is working.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2020:51:45.png)  
If you see a window similar to this, both partitions have been successfully made!
Take note  of the field labeled `partition` for the `ubuntu` partition we created. This is the path to the partition, and you will need it for the next steps, write it down!

THIS IS IMPORTANT. Remove the USB drive, wait a couple of seconds, and reinsert the USB drive.

## 2.3 Unetbootin
Close `GParted` and then switch back to the terminal, and then enter:

    sudo apt-get install unetbootin
and then enter:
    unetbootin
to start the program

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-22-30.png)  
Click the dropdown menu labeled: `== Select Distribution ==`.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-23-30.png)  
select `Ubuntu`. Then click the dropdown menu labeled: `12.04_Live` and then select `14.04_Live_x64` THIS IS IMPORTANT!! You need to select this option so you can have a 64 bit operating system!

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-24-15.png)  
Click the dropdown menu at the bottom center labeled `Drive`. Select the partition you wrote down earlier.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-25-38.png)  
Your window should look this now, except `Drive` should be the partition you wrote down earlier. If everything looks right click `ok`.

![](https://github.com/brendenyule/NativeToshibaCB2Guide/blob/master/img/liveusb/Screenshot%20from%202015-08-03%2018-27-00.png)  
You should now see this window, wait for download and installation to complete!

[Proceed to step 2](https://github.com/brendenyule/NativeToshibaCB2Guide/wiki/Remove-Write-Protect)