This page is the documentation for our 2025 Reefscape robot Coraline.  
Sections are broken down into categories (Subsystems, Commands, General), then further broken into their files, and finally their individual methods. 
Be aware that there will be several methods or lines of code that are either empty or commented out.  

# Subsystems
## AlgaeArm.java
Controls the robot arm used to knock off algae. Uses a Spark Flex motor with ID 9 and two limit switches (bottom and top) on channels 4 and 5 respectively. Operated by the right joystick of the operator controller.  
  
  
### Initial()
Calls the (potentially poorly named) initialize method from SparkConfigure.java.  
### getArmBottomLS() method
Returns the **value** (boolean) of the limit switch for the bottom of the arm. This is "normally open," meaning code is executed when the switch is actuated and the circuit is closed.  
### getArmTopLS()
Same as above but for the LS at the peak of the arm's reach  
### SetSpeed(double speed) 
Sets the speed of the algae arm based on the value (speed) passed into the method from Robot.java. It is halved and negated to account for the xbox controller and to make the arm less sensitive. The speed value is from 0 to 1.
  
  
## AlgaeWheel.java  
Controls the wheels on the algae arm used for rolling the algae out of the reef and for picking up the algae by squeezing it. Uses a Spark Flex motor with ID 10. The relative encoder and limit switch (named LS_elevator) are unused. Operated by the A and B button of the operator controller.
  
  
### Initial()  
Calls the initialize method from SparkConfigure.java
### SetSpeed (double speed)
Sets the speed of the wheel based on the value (speed) passed into the method from Robot.java. The speed value is from 0 to 1.  
### getEncoder()  
Gets the position value of the algae wheel motor's encoder. This method is currently unused.

## Camera.java
This file is used specifically to initialize a webcamera connected to the roborio.
The webcamera interface/POV is shown through shuffleboard.

### Initial()
Iniitalizes the webcamera and setting the sources of the USB connection
### ToggleCamera()
Controls the direction of the camera sources

## Driving.java
This file contains all of the necessary components for driving operations for the robot (Turning motors, configuring motors, initalizing, etc.)
The drive motors uses canIDs 1-4 (Check Constants.java for more informaiton)

Lines 38-58 are methods that return certain values.  driveRobotRelative() and resetPose() are purposely empty as they were test methods. getRobotRelativePSeeds() and getPost() were methods inteded for pathplanner, due to time constraints we did not utilize them during our competition March 2025.

Lines 67-105 are not necessary for this years robot.  This chunk of code was intented to test SYSID (A form of calibration) and pathplanner (autonomous pathing) 

Lines 108 - 152 configures the sparkMax motors used for the chassis. 


