#Prerequisites
* a Raspberri Pi
* some DS18B20, DHT22 and/or DHT11 sensors
* adafruit's [DS18B20](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing) binary and/or [DHT](https://learn.adafruit.com/dht-humidity-sensing-on-raspberry-pi-with-gdocs-logging/software-install-updated) binary from their site
* [1-wire bus enabled](https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=145200)
* date & time configured via `sudo raspi-config` and automatic time sync via `sudo apt-get install ntpdate
`

Watch out
* If you use dht11 sensors, don't change the filenames to dht22, it will still work. Only do what's described below
* Linux takes upper/lower case very seriously! (i.e. "Dht22.py" is not "dht22.py")
* note that on the Raspberry Pi i have found the GPIO method for the DHT22 to be highly unstable, so i can't recommend using multiple DHT22 sensors using GPIO (you may try, tough), only a single one can be used over SPI (afaik)
* The more the Raspi has to do (i.e. webserver, downloading etc.), the less stable this will become
* Warning: script code may contain swearing

So, let's get started!

First of all, goto /home/username/ and make the folder bin via
`git clone https://github.com/thirschbuechler/raspitemp_thingspeak.git bin`
or create a temporary directory and move all the files there.

Then,
`git clone https://github.com/ondrej1024/foxg20 foxg20`
if you want to use the best DHT22 libary i am aware of (you can remove the other folders inside foxg20, only dhtlib is needed).

Now, you need to look through all Python (.py) files:
* insert your Raspi username and your write-enabled Thingspeak API-Key where needed
* insert how many sensors you have
* insert the sensors' serial numbers (ds18b20: "raw"-file)
* fill in, copy or delete initializations

##How initializations work
(It is documented in the files, but i'll give you a short explanation anyways)

each ds18b20 needs this block (replace x with actual number, starting at 0):
fails[x]=0  
sensors[x]=fieldnumber  
where fails is for logging purpuses and the fieldnumber states which field of your channel it goes to (the name is irrellevant here)

each dht22 needs one of these arrays:
Nodes[x][0]=sensortype (11 or 22)  
Nodes[x][1]=SPI or GPIO-Pin  
Nodes[x][2]=fieldi for temperature  
Nodes[x][3]=fieldj for humitity  
Nodes[x][4]=0 (logging number has to be 0 at start)

##Test
For testing, you may type
`sudo python dht22.py` or
`sudo python ds18b20.py`,
depending on the sensor.
(If it says "file not found" include the full path to the file, i.e. `sudo python /home/username/bin/ds18b20.py`

In case it won't work, you may have to `chmod 755 filename` all script files (which makes them executable).

If all goes right you see absolutely nothing, apart from some activity on your Thingspeak-channel in your webbrowser. You may open another terminal and goto the subfolder "logs" and open `tail -F ds18b20.out -F dht22.out` to trace errors (use a capital "-F" !!) or i.e. use Notepad++ over samba and its "monitoring"-plugin.

##Automatic Start and Watchdogs

To automatically start both sensor-systems on boot and add
`crontab -e` and input

    #Start the Sensorystem on boot
    @reboot /home/username/bin/T-dog.sh
    @reboot /home/username/bin/T-dog2.sh

    #unleash the hounds every 15min
    */15 * * * * /home/username/bin/T-dog.sh
    */15 * * * * /home/username/bin/T-dog2.sh

then save and reboot to see whether it actually works (as described in the "Test"-section).

##Webinterface

Now, as the scripts has been set up, let's get to the Webinterface.

You can try it out even without doing the last steps, just open the file `Temp.html` from the folder "raspiwebgui" (the Demo-data is garbage, tough) or look at "webinterface_screenie.png".

So, for getting your data you have to change the API-Key in `Temp.html` and `tempr.html`.
If you want to have the fancy gauges, too, you have to create a iobridge account fist.
Then, for each gauge you have pipe its Thingspeak-field into a Iobridge-widget, get the html-code and place it in `Temp.html`, the commented-out templates are, which look something like `<!!iobridge ...>`

You may send the webgui-folder to someone else, but remember he can read it as long as you don't change the "read"-key of your Thingspeak-account!
Alternatively, one may keep it on the local computer, or set up a Webserver.
Google "Raspberri Pi Webserver" for more information.
After having set up the server, put the folder inside the www directory, probably fix permissions of all files so the webserver is allowed to open them, and access the page via `//serverip/raspiwebgui/Temp.html`.

Or, you could put it on a Usbdrive, stick that into your router, and "share" the drive (as i do, because the Raspi did this slower than my router. I look at the charts via `ftp://serverip/share_1/raspiwebgui/Temp.html`).
##Debugging and Maintainance
The scripts are configured to automatically create logs, see section "Test".

Unless you have a constant error state (i.e. no internet for quite some time), the files shouldn't get too big (as repeating sensor errors, i.e. a disconnected sensor, will quit logging after 5 times in a row, but will restart if the device comes online again).
Anyway, you may want to delete old logfiles after some time, right now there's no automatic deletion setup.

Also, there's an example log between the files `example_log.out`.

##Enjoy

Hopefully, you've set everything up and it runs kinda stable.

If you have any generic linux questions, please try to google first, and if you find nothing then post it on stackexchange.com and/or ask/tell me if you think it's installation relevant.

Nevertheless, i'll be happy to respond to specific questions if i have time and to hear from anyone who has successfuly set up his sensorstation using my scripts;)

Cheers.