# Manual driving controls: DONE

Drive the robot using the two joysticks on the primary Xbox controller. Use one of the buttons as a "turbo" control, to make the robot go faster. Use the Neos for driving.

# Manual driving straight: DONE

Use the gyroscope to help the robot drive in a straight line when the left/right joystick is close enough to the center.

# Manual grabber/elevator controls: DONE

Get control requirements from Katie, and set up the button/joystick assignments accordingly.

## Driver controls
- left stick: forward/reverse
- right stick: left/right
- Turbo: B button
- Brake: A button
- Rollers forward: bumper right
- Rollers backward: bumper left
- Buttlifter up: trigger right
- Buttlifter down: trigger left
- AUTONOMOUS: NavRocketPortCommandGroup: POV Left
- AUTONOMOUS: ClimbDownCmdGroup: POV Down
- AUTONOMOUS: ClimbCommandGroup: POV Up


## Gunner controls
- Gripper push the ball away: B
- Gripper pull the ball in: A
- Open grabber: left bumper
- Close grabber: right bumper
- Tilt up grabber: Y
- Tilt down grabber: X
- Elevator up: trigger right
- Elevator down: trigger left
- AUTONOMOUS: Elevator Up command: POV up
- AUTONOMOUS: Elevator Down command: POV down


# CAN assignments

- left motor: 8 (SparkMax)
- right motor: 9 (SparkMax)
- buttlifter rollers: 3 (TalonSRX + encoder)
- buttlifter: 4 (TalonSRX + encoder)
- elevator left: 6 (SparkMax)
- elevator right: 7 (SparkMax)
- grabber tilt: 5 (TalonSRX)
- grabber open/close: 10 (TalonSRX)
- gripper left belt: 1 (TalonSRX)
- gripper right belt: 2 (TalonSRX)


# Drive to rocket port - Tune/Calibrate
Can be used when the robot is "almost" on the tape line. Robot drives forward slowly. Use the downward-facing Pixy camera to detect the tape line in front of the port and stop when we're over it. Turn to align with the tape. Drive forward until the sonar reports our distance to be close enough.

Link to Josh's Pixy Cam API: https://github.com/PseudoResonance/Pixy2JavaAPI/blob/master/src/main/java/io/github/pseudoresonance/pixy2api/Pixy2Line.java


1. Get the number of degrees we need to turn. (Eventually this will come from the Pixy camera, but use a method that returns a constant value like 90 degrees for now.)
2. Get the current heading from the gyroscope 
3. The target heading is the current heading plus degrees to turn
4. In execute(), check to see if we have turned to be "close enough" to target heading. If we are close enough, command is done. Otherwise, turn the robot in the appropriate direction.

# Climb to 3rd level of hab - Tune/Calibrate

Do these things in order (as ClimbCommandGroup):

1. Set all drive and buttlifter motors to Brake Mode
2. Lift the grabber into climbing position
3. Drive to wall
4. Climb to the correct height with the buttlifter and elevator motors. Use gyroscope to tell how to adjust speed of motors so that robot stays level.
5. Use the buttlifter roller to drive forward until it touches the wall
6. Lift up buttlifter
7. Drive forward a bit

# Climb down off high hab level - Tune/Calibrate

If we want to start on the highest level of the hab, we need to do this:

1. Put drive motors in brake mode
2. Lower the grabber into rolling position
3. Back up until the buttlifter is hanging off the edge
4. Lower the buttlifter
5. Back up buttlifter until all wheels are off the hab
6. Lower elevator and buttlifter, using gyroscope to stay level
7. Back away until clear of the hab
8. Lower the elevator

# Elevator up/down a level

Send the robot up or down to the next level, where a level is 1st hatch cover, 1st ball chute, 2nd hatch cover, etc.

# Grab a ball

Until we have the ball, use the Pixy cam to find the biggest ball in the image and turn to face the ball. If it is close enough (big enough), activate the grabbers to grab the ball. Otherwise, move towards the ball.


# Grab a hatch cover

???


# Place a hatch cover

???

