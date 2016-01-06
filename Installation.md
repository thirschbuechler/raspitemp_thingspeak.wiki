#Prerequisites
* a Raspberri Pi
* some DS18B20, DHT22 and/or DHT11 sensors
* adafruit's DS18B20 binary and/or DHTxx binary from their site

So, let's get started!

First of all, goto /home/username/ and make the folder bin via `git clone https://github.com/thirschbuechler/raspitemp_thingspeak.git bin` or create a temporary directory and move all the files there.

Then, `git clone https://github.com/ondrej1024/foxg20 foxg20` if you want to use the best DHT22 libary i have found so far. (you can remove the other folders inside foxg20, only dhtlib is needed)

Now, you need to look through all Python (.py) files:
* insert your Raspi username and your write-enabled Thingspeak API-Key where needed
* insert how many sensors you have
* insert the sensors' serial numbers (ds18b20: "raw"-file)
* fill in, copy or delete initializations

##How initializations work
(It is documented in the files, but i'll give you a short explanation anyways)

each ds18b20 needs this block (replace x with actual number, starting at 0)
fails[x]=0  
sensors[x]=fieldnumber  
where fails is for logging purpuses and the fieldnumber states which field of your channel it goes to (the name is irellevant)

each dht22 needs one of these  
Nodes[0][0]=sensortype (11 or 22)  
Nodes[0][1]=SPI or GPIO-Pin  
Nodes[0][2]=fieldi for temperature  
Nodes[0][3]=fieldj for humitity  
Nodes[0][4]=0 (logging number has to be 0 at start)

##Test
For testing, you may

##Automatic Start and Watchdogs

