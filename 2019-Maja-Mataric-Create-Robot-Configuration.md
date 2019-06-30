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
       * The arm is as low as possible
       * The pinchers are open as far as possible
  * Interaction: Check Connections
  * Interaction: Check Start Box Boundaries
  * Interaction: Check Game Board is Good
  * Interaction: Run Program and Train for Start Light
* State: Starting Robot
  * Interaction: Signal Start
  * Interaction: Run and Manage Timer
* State: Performing Game Stage
  * Interaction: Configured Interaction Name (Interaction Pattern Name)