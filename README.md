
# Deye-AI-W5.1-8P1-AU-B-modbus
This file brings information from your 1ph Deye AI-W5.1-8P1-AU-B inverter's wifi module into Home Assistant via Modbus TCP over your local network, no cloud. This is not for the older Solaman style unit. Requires Deye dongle firmware 1.7.2 
Home Assistant will read various data from your invertor's Wi-Fi dongle. This just makes that easier to setup.

1. Place modbus.yaml in your home assistant directory, add **modbus: !include modbus.yaml** in configuration.yaml 
2. Work out the IP address of the Wi-Fi module using your router. Type the address into modbus.yaml. I had to set the IP address to manual inside the dongle settings, reserving the DHCP lease wouldn't stop it changing
3. Turn the 2nd comms link on in the wifi module webpage, set to modbus TCP. Set the port to 502.
3. HA should load up all the entities. If it's not -   a) Is your dongle firmware up to date? If it's not you won't have a 2nd connection available.
      b) Is your HA up to date? You'll want 2026.9 using this specific method.
      c) If you're not getting modbus data, use Modbus Manager on a pc to poll the wifi dongle using 'read holding registers' in decimal. This is a good list to read data https://modbusmanager.com/deye-sunsynk-growatt-modbus.html you'll find support there for 3ph units too, just load the different addresses in. 
4. Don't set it to poll too often, given it's also running the Deye cloud.
5. If you know enough to get yourself into trouble but not enough to get out of it, DON'T WRITE DATA, only read it. I cannot stress this enough

This software is provided **"as is"**, without warranty of any kind, express or implied. 
* **Use at your own risk:** You are solely responsible for how you use this code and any consequences that result from it.
* **No liability:** The author(s) and contributor(s) are not responsible or liable for any damages, data loss, security issues, system failures, or other problems that may arise from using, modifying, or distributing this software.
* **No support guaranteed:** There is no obligation to maintain, update, or provide support for this project.
By downloading, installing, or running this code, you agree to these terms.

There is no licence, I'm not a programmer, I just couldn't find anything online for the newer Wi-Fi dongles that had it all spelled out in a way I understood it. This is to help others like me.   
Don't be a tard and brick your inverter by not understanding what you're doing, stick with the Deye cloud app. 
The graphic is 'Power Flow Card Plus' and the bar graph is just a Distribution Card. 


<img width="566" height="736" alt="deye" src="https://github.com/user-attachments/assets/a98d5bcd-dd2d-46c8-9567-f627a359455a" />
<img width="967" height="628" alt="sample" src="https://github.com/user-attachments/assets/b5d4c864-b415-4967-806b-37b9b30100d9" />

