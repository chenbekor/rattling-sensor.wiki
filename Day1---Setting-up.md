the project is part of my son's involvment in a school scientific assignment to research some fact related to humans and animal interactions. The mission we decided to work on is researching the human - dog relations. For that we will use a sensor that records dog's tail rattling in realtime (gathering phase) and offload the recorded data (offline phase) in order to analyse the data and try to correlate it with humans interaction with the dog. We will try to show/prove that there is a strong correlation between dogs rattling and the existence of humans around them. I guess that this is a well know fact - but it will be nice and educating to conduct this experiment with my son.

today (23rd of December 2016) we got the basic hardware from school (OpenLog module, accelerometer module and an Arduino Leonardo board) to kick off this project. I decided to document everything here.

we managed to hook up the openlog module (the module that will record the data) using a FTDI board (from another project we did a few years back). we wanted to initially communicate with the module via a serial port without hooking up an Arduino just to see if we can enter "command mode" where we can list all files on the SD card and perform some basic filesystem operations through the terminal. It wasn't as smooth as we imagined..

We found an old mobile phone at home which had an old 8GB SD Card in it- perfect for our needs. We extracted the SD Card from the phone and hooked it up to the OpenLog module. We had hard times booting up the module. After a while - we noticed a "Card Error" message in the Serial Terminal (btw we use CoolTerm). We managed to format the card, and everything works!. We can list files, read file content, review remaining space on the card etc. We are still not able to download the files easily to the laptop without removing the SD Card. I hope we can find a way to do that later. It is very cumbersome otherwise.

![basic wiring of OpenLog](https://github.com/chenbekor/rattling-sensor/blob/d3bbf34cebad730c4923209155c8ffb7f26242e2/docs/WhatsApp%20Image%202016-12-24%20at%2000.31.54.jpeghttps://github.com/chenbekor/rattling-sensor/blob/d3bbf34cebad730c4923209155c8ffb7f26242e2/docs/WhatsApp%20Image%202016-12-24%20at%2000.31.54.jpeg)

So - we are very happy with the first day. We got the basic OpenLog up and running.

Next, we will try to hook up the Arduino, record some data and load this data to the PC.

