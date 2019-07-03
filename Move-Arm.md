The interaction moves an arm to a given position.

# Roles and Their Requirements

## Role: Servo
The servo moves the loaded arm to a requested position at a requested speed.

### Requirement: Move Arm to Desired Position
> Failure: No Movement
* Not plugged into Wallaby
* Not plugged into correct port on Wallaby.

> Failure: Arm does not stop at desired position
* Wallaby battery is low
* Requested speed is too fast for heavy load

### Requirement: Move a heavy load
> Failure: Can't lift load
* Move arm faster until momentum is gained; then move slower
* Shorten arm
* Lighten load

## Role: Wallaby
The Wallaby commands the servo to move the loaded arm to a requested position at a requested speed.

### Requirement: Request New Arm Position using a Desired Speed
> Failure: Describe how the requirement can fail and what may cause it.

> Failure: Describe how the requirement can fail and what may cause it.

## Role: Arm
Description of Role

### Requirement: Short Requirement Name
> Failure: Describe how the requirement can fail and what may cause it.

> Failure: Describe how the requirement can fail and what may cause it.

## Role: Load on Arm
Description of Role

### Requirement: Short Requirement Name
> Failure: Describe how the requirement can fail and what may cause it.

> Failure: Describe how the requirement can fail and what may cause it.

## Role: Robot Structure
Description of Role

### Requirement: Short Requirement Name
Describe Expected Behavior
> Failure: Describe how the requirement can fail and what may cause it.

> Failure: Describe how the requirement can fail and what may cause it.

# Previous Implementation Examples
## Mechanical Component Type
### Specific Mechanical Component Example
Show picture of component example and describe it

## Code Snippets
### Specific Code Example
`Code with Comments` 