This is the configuration of the 2019 Maja Mataric Create Robot.  This robot will place the water cube on the burning skyscraper.

![Create Robot](https://github.com/maja-mataric-team-from-wabash-valley/Agile-Approach-To-Botball/blob/master/create.png)

* State: Preparing to Stage Robot
  * Interaction: Switch Batteries
  * Interaction: Check Press A is Off
  * Interaction: Check Servos and Motors
* State: Staging Robot
  * Interaction: Place and Align Robot
    * 2.75" from right side with claw pointing to left
    * Running program will disable the servo so:
       * The arm is as low as possible, placed on the rest attached to lego robot
       * The pinchers are open as far as possible
  * Interaction: Check Connections
  * Interaction: Check Start Box Boundaries
  * Interaction: Check Game Board is Good
  * Interaction: Run Program and Train for Start Light
* State: Starting Robot
  * Interaction: Signal Start
  * Interaction: Run and Manage Timer
* State: Beginning Game
  * Interaction: Servos Enabled and Positioned
  * Interaction: Close Claw
  * Interaction: Raise Arm to Vertical [(Move Arm)](https://github.com/maja-mataric-team-from-wabash-valley/Agile-Approach-To-Botball/wiki/Move-Arm)
* State: Identify Burning Tower
  * Interaction: Turn Toward Towers
  * Interaction: Move Forward to Black and Silver Line
  * Interaction: Reads Camera to Find Yellow and Red Near Each Other
  * Interaction: Identifies Which Tower is Burning
* State: Acquiring Water
  * Interaction: Moves Back to Start Line
  * Interaction: Rotates Counter Clockwise
  * Interaction: Moves Zig-Zag to corner of starting box
  * Interaction: Lower Claw [(Move Arm)](https://github.com/maja-mataric-team-from-wabash-valley/Agile-Approach-To-Botball/wiki/Move-Arm)
  * Interaction: Grip Water with Claw
  * Interaction: Raise Arm quickly to carry [(Move Arm)](https://github.com/maja-mataric-team-from-wabash-valley/Agile-Approach-To-Botball/wiki/Move-Arm)
  * Interaction: Raise Arm slowly to vertical [(Move Arm)](https://github.com/maja-mataric-team-from-wabash-valley/Agile-Approach-To-Botball/wiki/Move-Arm)
* State: Place Water on Tower
  * Interaction: Reverses Zig-Zag back to center of starting box
  * Interaction: Rotates clockwise to face towers
  * Interaction: Moves Forward to Black and Silver Line
  * Interaction: Rotates to Burning Tower
  * Interaction: Moves Forward Slightly
  * Interaction: Lower Claw [(Move Arm)](https://github.com/maja-mataric-team-from-wabash-valley/Agile-Approach-To-Botball/wiki/Move-Arm)
  * Interaction: Releases Water From Claw 