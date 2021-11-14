In the [Setting up](wiki/Setting-up) you can find the explanation for the options that are required to connect the Arduino with Brunner CLS2Sim.

Besides those, there are some other options. They are divided between the `Profile` and the `Options` tabs

## Profile tab
![BrunnerDX profile](https://user-images.githubusercontent.com/15045950/141687003-76121cc8-c903-447d-bea4-24100670033d.jpg)

You'll find here anything related to the forces and more frequent parameters.

### Force
How strong do you want the forces to be

### Delay
This option helps mapping the axes in some games. There are games that detect which device and axis is the first to be moved. While you are running this program you will have the Brunner device and the Arduino device (x and y axes) moving at the same time. That can be problematic if the game sees two joysticks moving and it doesn't let you choose which one to map. You want to map the Arduino axes for getting force feedback.

This solution involves setting the delay at let's say 5 seconds, then moving the joystick (only the Brunner will move as the Arduino is delayed) then you click on the game on whatever control you want to map and then after a few seconds the Arduino will move and the game will detect it.

Of course remember to set the delay back to 0 to play! Forces will be deactivated while the delay is active.


## Options tab
![BrunnerDX options](https://user-images.githubusercontent.com/15045950/141686832-6ee8a6e9-12a4-4983-969f-c81ccf2618ac.jpg)

You'll find here options related to connecting to CLS2Sim.

### Open CLS2Sim
Open CLS2Sim in `External control` mode on opening BrunnerDX.
This will automatically disconnect the `External control` mode next time you open CLS2Sim so it makes switching between sims easier.

### Auto Connect
It will try connecting to the Arduino and CLS2Sim shortly after opening BrunnerDX.



