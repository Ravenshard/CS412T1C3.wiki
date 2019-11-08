# 1. Purpose
***
Line Follow Bot is a node where a turtlebot follows a white line that is in front of it.  If there is no white line in front of it, the robot will not move forward.  Line Follow Bot stops at reds lines that cross over the white line, and sometimes performs one of three special events at these lines.  The three special events will be described later.

# 2. Pre-requisites
***
Required: Kobuki Turtlebot, and a ASUS RGB-D sensor

First, make sure you have ROS kinetic installed on your machine, follow the [tutorial](http://wiki.ros.org/kinetic/Installation/Ubuntu) on ROS wiki.

After ROS is installed clone the GitHub repository onto the root of your computer, run the following command line commands:

`cd ~`

`git clone https://github.com/Malcolm1998/CS412T1C2.git`

Once you have downloaded the repo, you will have everything you need to run the program.  The repo also has all the source code for the node.  You do not need to move the folder anywhere special as there is no launch file.

The ASUS camera must be placed a certain way. Place the camera at the usual spot the camera is placed in for most demos and competition. That is in the back of the robot, facing the front of the robot. However, make sure the camera is tilted down so that a tiny row of black from the turtlebot can be seen at the bottom of the video produced by the camera. Lastly, make sure the camera's tilt is anchored as it likes to to tilt up if the robot vibrates.

Lastly the lights should be slightly dimmed from their maximum brightness

# 3. Execution
***
You will need at least three terminals to run the program.  There are three more optional programs you can run.  Here are the three commands you will definitely have to run.  

`roslaunch turtlebot_bringup minimal.launch`

`roslaunch turtlebot_bringup 3dsensor.launch`

`./line_follower.py`

In order to run the command `./line_follower.py`, you may need to change the file to be an executable.  If you receive an error running that command, run the follow command.  The below command changes the file to now be executable.

`chmod +x line_follower.py`


There are three optional files.  First is roscore, which is the core service of ros.  The second is rviz.  Rviz allows you to see what the robot is seeing.  The last is smach_viewer, which allows you to see the state of the state machine.

`roscore`

`roslaunch turtlebot_rviz_launchers view_robot.launch`

`rosrun smach_viewer smach_viewer.py`

Assuming everything is running, you are now good to go!  Make sure you execute `./line_follower.py` last and when the robot is at the start position of the course, otherwise your turtlebot will take off on you before you're ready!  Make sure to have a seatbelt nearby if your laptop is seated on top of the robot. It is also worth noting that the robot can only do one full lap, but it will attempt and fail to do more. To stop the robot press ctrl-c.

# 4. State Machine
***
![competition report 3 state machine](https://user-images.githubusercontent.com/35471549/68450530-a570fb80-01a8-11ea-8bf0-9649381d9e2f.png)

The program starts at the WAIT state where it waits for the connected controller's right trigger to be pressed. After the press, the program will go to the FOLLOW_LINE state. The FOLLOW_LINE state and STOP state that are not in a nested state machine, are used in the default behaviour of the robot, if it does not detect any red lines that represent an event. The FOLLOW_LINE state will make the robot follow the white line until it detects enough red pixels. When it does detect enough red pixels, the robot transfers into the STOP state. The STOP state keeps track of and increments the number of red tapes detected. When FOLLOW_LINE goes to the STOP state, the number of red tapes detected goes up by one, and the robot follows the line a little longer and stops. Depending on the red tap count the robot will either switch back to the FOLLOW_LINE state or to one of the nested state machine events. 

## 4.1 Nested State Machine: EVENT_ONE

EVENT_ONE is the first nested state machine to be called. There are three main states in this nested state machine: ROTATE_LEFT, COUNT, ROTATE_RIGHT. The state machine begins at ROTATE_LEFT, where the robot turns 90 degrees left to face the tubes. The state machine then transitions to COUNT, where the the robot produces a certain amount of sounds based off how many individual red shapes it sees. Then the state machine transitions to ROTATE_RIGHT, where the robot turns 90 degrees right to face the white line. Lastly, the state machine transitions to SUCCESS1.

## 4.2 Nested State Machine: EVENT_TWO

EVENT_TWO is called after EVENT_ONE has been completed, and the respective red tape has been detected. There are five main states in this nested state machine: ROTATE_LEFT, FOLLOW, STOP, CHECK, ROTATE_180. The state machine begins at ROTATE_LEFT, where the robot turns 90 degrees left to face the detour white line. The state machine then transitions to FOLLOW, which is exactly the same as FOLLOW_LINE state. The state machine then transitions to STOP, which is also very similar to STOP in the default behaviour. After the robot stops, the robot will be facing the board with shapes. Which means the state machine will transition to CHECK. CHECK makes the robot produce a certain amount of sounds based off how many shapes it sees. CHECK also stores the shape of the green cutout. After checking the state machine then transitions to ROTATE_180, where the robot turns 180 degrees to face the detour line. The state machine then transitions back to FOLLOW, to follow the detour line back to the main line. Then, once again, the state machine transitions to STOP, to stop on the main white line. the state machine, will once again transition to ROTATE_LEFT, so that the robot faces the main white line, putting the robot back on track. Lasty, the state machine transitions to SUCCESS2

## 4.3 Nested State Machine: EVENT_THREE

EVENT_THREE is called after EVENT_FOUR has been completed, and the respective red tape has been detected. There are five main states in this nested state machine: ODOM_FOLLOW, ROTATE_LEFT, CHECK, ROTATE_RIGHT.
The state machine begins at ODOM_FOLLOW. The ODOM_FOLLOW state makes the robot follow the line for a set distance based of the robot's odometer. The state machine then transitions to ROTATE_LEFT, where the robot turns 90 degrees left to face the shape. The state machine then transitions to CHECK, where the robot will make a sound if sees the shape that it saw in event 2. No sound will be made if there is no shape match. The state machine then transitions to ROTATE_RIGHT, where the robot turns 90 degrees right to face the white line again. The state machine will loop back to ODOM_FOLLOW from ROTATE_RIGHT twice running the same states again for the other two shapes. After all the loops have been completed the state machine transitions from ROTATE_RIGHT to SUCCESS3

## 4.4 Nested State Machine: EVENT_FOUR
EVENT_FOUR is called after EVENT_TWO has completed and before EVENT_THREE has started. The state machine starts at LOCALIZE. LOCALIZE first makes the robot move forward and right a certain distance using odometry. After the odometry move, the robot turns 350 degrees to make sure it is localised with the map. After this state, the remaining states in EVENT_FOUR use move base and maps to navigate. So now the bot goes through all the BOX states 1 through 8. Each box state has a map position and rotation that the bot must achieve. After the bot has achieved a position and rotation goal, each box state checks if the robot is facing a marker or in  predefined stop location given by the controller. If the robot is facing a marker, a green light is turned on for 5 seconds and then shut off. If the robot is in predefined stop location given by the controller, a orange light is turned on for 5 seconds and then shut off. The marker detection may not work ad the secondary camera may block part of the marker. Furthermore, we did not have enough time implement something to detect the shape similar to the green shape detected in EVENT_TWO. After the bot has completed all the box states, the program transitions to the RETURN state. This state sets a position and rotation goal which brings the robot to the white line, that leads to the red tap, that starts EVENT_THREE. Finally the machine transitions to SUCCESS4.

## 4.4 Other Infomation
DONE, DONE1, DONE2, DONE3 and DONE4 states are used for ending the program when the user presses ctrl-c. DONE actually ends the program, but DONE1, DONE2, DONE3 and DONE4 stop their respective nested state machine before moving the robot state to DONE. SUCCESS1, SUCCESS2, SUCCESS3 and SUCCESS4 are used when a nested state machine event has been successful. The SUCCESS states transitions the state machine to the default FOLLOW_LINE state.

# 5. Code

## 5.1 Box State
Here is a one box state from EVENT_FOUR. Each box class/state has very similar code.
```python3
class Box1(smach.State):
    def __init__(self, callbacks):
        smach.State.__init__(self, outcomes=['box2', 'done4'])
        self.client = actionlib.SimpleActionClient('move_base', MoveBaseAction)  # Start move base server
        self.client.wait_for_server() # Wait for move_base server
        
        # The block below sets position and orientation which were measured earlier
        self.target = MoveBaseGoal()
        self.target.target_pose.header.frame_id = "map"
        self.target.target_pose.header.stamp = rospy.Time.now()
        self.target.target_pose.pose.position.x = -1.54587139462
        self.target.target_pose.pose.position.y = -0.972597373004
        self.target.target_pose.pose.orientation.x = 0.0
        self.target.target_pose.pose.orientation.y = 0.0
        self.target.target_pose.pose.orientation.z = 0.824532695146
        self.target.target_pose.pose.orientation.w = 0.56581431109
        
        self.callbacks = callbacks  # Set callbacks instance used by all states
        self.led_pub = rospy.Publisher('/mobile_base/commands/led1', Led, queue_size=1)  # Get the led publisher

    def execute(self, userdata):
        global shutdown_requested
        
        # Go to goal position
        self.client.send_goal(self.target)
        self.client.wait_for_result()
        print("Goal reached")
      
        # After going to goal position/orientation look for tag/marker and check if the current box is the parking spot set by the controller 
        if self.callbacks.tag_visible:
            # If a marker is visible
            self.led_pub.publish(1)  # turn on green light
            time.sleep(5)
            self.led_pub.publish(0)  # turn light off
        elif self.callbacks.target_box == 1:
            # If current box is the parking spot set by the controller
            self.led_pub.publish(3)  # turn on orange light
            time.sleep(5)
            self.led_pub.publish(0)  # turn light off

        if shutdown_requested:
            # If ctrl-C has been pressed stop nested state machine
            return 'done4'
        else:
            # else go to the next box brute force style
            return 'box2'
```