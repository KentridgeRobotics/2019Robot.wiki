How to drive in a straight line

There are a lot of cases where we want the robot to drive in a straight
line. This describes how to make an autonomous command that drives straight
ahead. 

1. We will be using the method Gyroscope.getInstance().getHeading() to tell us our current compass heading.

2. in intialize(), you want to figure out which direction you are pointing at the beginning (this is the
    "original heading"), and remember that until the Command is done. Get your current heading from the 
    Gyroscope and store it in a member variable in the Command.

3. in execute(), you want to see if the robot needs to turn to get back to its original harding.
    Get your current heading from the Gyroscope, and then find the difference between your
    current heading and your original heading. (originalHeading - currentHeading)

4. Then, also in execute(), when you are calling arcadeDrive(), you need to figure out how much
    to turn, and in which direction, in order to move the robot back towards the original heading.
    Helpful hint:
        - turnRate for arcadeDrive() must be between -1.0 and 1.0. So it's probably a good idea to use
            math to make turnRate -1.0 if the difference is -90 degrees, and +1.0 if the difference is
            +90 degrees. (Or something like that)
