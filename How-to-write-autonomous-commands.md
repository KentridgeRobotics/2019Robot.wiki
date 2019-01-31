A command is how you tell the robot to do something, and an autonomous command is how you tell the robot to do something on its own, without a human guiding it or telling it to stop.

So how do you write an autonomous command?

Start with an idea of what you want: I want the robot to pick up a ball that is bouncing across the field. I want the robot to climb onto the platform. I want the robot to put a hatch cover on the rocket.

Next, try to break down your idea into steps. 

Some of the ideas listed above can be broken down very naturally into a series of things to do, one after another. For example, climbing onto the platform might require a step of having the robot drive to the platform, and then rotate to be lined up, and then move an arm into position, etc. One thing after another, and once a step is done you just need to do the next step.

Some ideas can't be broken down into steps. For example, picking up a ball bouncing across the field can't be done in steps. You can't drive over to where the ball is and then do the next step, because the ball is moving.

So, now you have a list of steps (possibly a list with only 1 step in it). What next?

Now you write a Command for each step. A Command is a class that contains several methods, but the most important ones are:

`initialize` Whenever you trigger a Command to run (for example, by pressing a button), the Command's `initialize()` method is run one time. This method is your code's place to put any decisions that need to be made before you start giving the robot instructions about what to do. For example, if you want the robot to turn 90 degrees to the right, you might want to check the gyroscope to find out which direction the robot is heading at the start, so you can figure out what direction you want the robot to be heading at the end.

`isFinished` After the Command has been `initialize`d, the robot will start a loop in which, about every 20 milliseconds, it calls the Command's `isFinished()` method to find out if the Command is finished yet. If `isFinished` returns `true`, then the Command is finished and the robot will move on to doing something else.

`execute` If the Command is not finished yet (`isFinished` returned `false`), the robot will call the Command's `execute()` method. `execute` is called at the same rate as `isFinished`, about every 20 milliseconds. The job of `execute` is to do whatever needs to be done in a particular 20 millisecond slice of time to accomplish the Command's action.

And if your idea is broken down into multiple steps? Then you write one Command for each step, and a CommandGroup to put together the sequence of steps into a single action.

| Method        | What it does  | Examples  |
| ------------- |:-------------:| -----:|
| initialize    | figure out what you're going to do | startHeading = gyro.getHeading(), startTime = System.currentTimeMillis() |
| execute      | make the motors run and figure out if you're done yet      | sparkMax.set(1.0), if (startHeading + 180.0 > gyro.getHeading() |
