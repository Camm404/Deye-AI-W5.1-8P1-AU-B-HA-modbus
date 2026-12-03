# Deye-AI-W5.1-8P1-AU-B-HA-modbus
This file brings information from your 1ph Deye inverter's wifi module into Home Assistant via Modbus TCP. This is not for the older Solaman style unit. Requires Deye dongle firmware 1.7.2 

Place the file in your home assistant directory, !include it in your main configuration file. Don't write unless you know what you're doing

1. Work out the IP address of the wifi module using your router and log in
2. I had to set the IP address to manual as leaving it DHCP and reserving it via the routers dhcp setting wouldn't stop it changing the address.
3. Turn the 2nd comms link on in the wifi module webpage, set to modbus TCP. Set the port to 502.
4. If you want, using Modmaster pc app, try reading some modbus registers. I used claude to help me configure the settings in the program, stress to it that you are to read only. Use 'read holding registers' only, everything is dec. Using this list https://modbusmanager.com/deye-sunsynk-growatt-modbus.html
5. I find reading frequency or voltage is an easy way to line up the data. I had to minus one from the address for it to line up (probably because one starts with 0 and the other starts with
6. That's how I created this file, it should just work for you. 
