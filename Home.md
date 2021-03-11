# Automated Coffee Machine with Raspberry Pi # 

Here is the repository for my automated coffee machine which can be controlled by a phone app to make you coffee in the morning. 

It works as follows:
* A two channel relays is connected to the raspberry pi, connecting to the power switch and the coffee switch
* A python script is ran on the PI which listens on a specific port
* When a message is received it confirms it's the correct message and calls the coffeeRoutine() function
* coffeeRoutine() turns on the machine, waits for it to be ready and makes the coffee.
* coffeeListener.py must be run as sudo and in the background if you want it to run indefinitely 
* port is 6565, can be changed
* coffee app has a fixed timer, to keep track of ECT (estimated coffee time). 
* timer can be changed based on coffee machine, some warm up  faster

## Images
![coffee machine](https://github.com/kungFuLambda/autoCoffee/blob/master/imgs/coffeMachine.jpg)
![app](https://github.com/kungFuLambda/autoCoffee/blob/master/imgs/appScreenshot.jpg)


