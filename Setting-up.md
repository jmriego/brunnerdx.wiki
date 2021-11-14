Welcome to the BrunnerDX wiki!

# Set up

With your Arduino connected, when you open the app you'll see a screen similar to this:
![BrunnerDX window](https://user-images.githubusercontent.com/15045950/141686705-2df51c92-3f17-4382-b3e8-f01cddb2f855.jpg)


## 1. Setting up your Arduino
The first time you run this program (and also after certain updates) you need to **click on "Upload Firmware"**.
This will install the firmware to make your Arduino Micro look like a Force Feedback Joystick.

After it completes **click on "Detect Ports"** as the Arduino port might have changed because of the firmware changing.

The Arduino can be connected to any COM port in your computer but it should have been autodetected.
If that's not the case you can choose a different port.


## 2. Setting up Brunner CLS2Sim to accept remote control
You need to go into settings of the Brunner CLS2Sim app and under the Remote control section, mark these options:
- [x] Enabled
- [x] External control
- [x] Send UDP response back to sender

![image](https://user-images.githubusercontent.com/15045950/108774421-8d68eb00-7557-11eb-982d-686ebac2362b.png)

## 3. Configure BrunnerDX to talk to CLS2Sim
Under options, make sure the IP and UDP port are the same as in the CLS2Sim app.

You can see how the IP (127.0.0.1) and the UDP port (15090) match in CLS2Sim and the `Options` tab in BrunnerDX (by default you don't need to change anything).

![BrunnerDX options](https://user-images.githubusercontent.com/15045950/141686832-6ee8a6e9-12a4-4983-969f-c81ccf2618ac.jpg)

Your numbers might be different but the only thing that matters is that they are the same in both apps

Also you want to activate roll and pitch in the main screen of CLS2Sim:

![image](https://user-images.githubusercontent.com/15045950/111084320-ad158280-8509-11eb-8329-9006b4a25fed.png)