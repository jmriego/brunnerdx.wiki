In the [Setting up](wiki/Setting-up) you can find the explanation for the options that are required to connect the Arduino with Brunner CLS2Sim.

Besides that, there are some other options:
![image](https://user-images.githubusercontent.com/15045950/110937350-2a829c80-832a-11eb-884b-309191f4c74b.png)

## Auto Connect
The program will try connecting to the Arduino and CLS2Sim shortly after running it.

## Force
How strong do you want the forces to be

## Delay
This option helps mapping the axes in some games. There are games that detect which axis is the first axis to be moved. While you are running this program you will have the Brunner device and the Arduino device (x and y axes) moving at the same time. That can be problematic if the game sees two joysticks moving and it doesn't let you choose which one to map. You want to map the Arduino axes for getting force feedback.

This solution involves setting the delay at let's say 5 seconds, then moving the joystick (only the Brunner will move as the Arduino is delayed) then you click on the game on whatever control you want to map and then after a few seconds the Arduino will move and the game will detect it.

Of course remember to set the delay back to 0 to play! Forces will be deactivated while the delay is active.