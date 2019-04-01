1. Constant intake current on grabber when grabbing balls.
    - Ensure both open/close limit switches are always properly being triggered when the grabber is fully open and closed. Run slight intake current when grabber is open, or do the following:
    - (Optional) Add limit switch, distance sensor, or other to detect when ball is in the grabber to run intake.
2. Re-tune elevator position values for lowered grabber.
3. Test maximum elevator height to ensure 3rd stage rocket ball is safe.
4. Create mounting for Pixy and Gyroscope that is securely mounted to prevent oscillation.
5. Remount drive and vision cameras with more durable materials and in a way that they are free of the elevator cable tether. (IR LEDs attach to 12V0.5A)
6. Charge RaspberryPi battery
7. Replace RaspberryPi with updated one that has improved vision tracking code
8. Elevator safety code to prevent using elevator when grabber is lifted
9. Test ultrasonic/IR sensors to ensure working order
10. Remount ultrasonic/IR sensors with more secure mounting
11. Butt Lifter PID tuning through SmartDashboard - IF USING PID, REMOVE ALL MANUAL CONTROL CODE IN `runIteration()` METHOD! Otherwise, robot will fall as soon as PID gets close
12. Will remap driver's controls for better efficiency. -NL