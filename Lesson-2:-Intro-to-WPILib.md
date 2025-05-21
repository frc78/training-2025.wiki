## What is WPILib?

- WPILib = The library/framework we use to program our robot in Java
- Built for FRC
- Contains useful classes and methods for interacting with many parts of the FRC control system
  - Handles: motors, sensors, joysticks, the driver station, etc.

Our job: use WPILib to design how the robot thinks and behaves

- E.g. organizing subsystems, defining commands, linking controls

## Goals For Today

- Understand how WPILib projects are structured
- Learn about how commands are defined and scheduled
- Make a small command to test it out

## WPILib Code Structure Overview

<img width="300" alt="image" src="https://github.com/user-attachments/assets/cd5cc293-8ab0-429f-aa36-da220a4b619a" />

## WPILib Program Flow Overview

<img width="869" alt="image" src="https://github.com/user-attachments/assets/a34fc33a-af95-4c0f-8a15-ac51e2e1fae8" />

- **Command Sources**: Responsible for starting commands
- **Commands**: Define robot behavior
- **Subsystems**: Responsible for the hardware, e.g. translating commands into motor output

## Command Sources: Triggers and Default Commands

- We bind Commands to Triggers (like button presses) in the `configureBindings` method inside the `RobotContainer` class
- We can also specify a **default command** for a Subsystem that runs continuously

Got it — here's the revised version with an **Examples:** section and short descriptions per example:

---

## Command Sources: Triggers and Default Commands

* We bind Commands to Triggers (like button presses) in `configureBindings` in `RobotContainer`
* We can also set a default command for a Subsystem to run when idle

### Examples

Run intakeCommand while A is held:
```java
driverController.buttonA().whileTrue(() -> intake.intakeCommand());
```

Set arcadeDriveCommand to run by default:
```java
drive.setDefaultCommand(drive.arcadeDriveCommand(
    () -> driverController.getLeftY(),
    () -> driverController.getRightX()));
```

### Declaring a Command object

- means defining an action
- **DOES NOT RUN BY ITSELF**

Examples:

```java
Commands.run(() -> { ... })
Commands.runOnce(() -> { ... })
Commands.sequence(cmd1, cmd2, ...)
cmd1.andThen(cmd2)
new InstantCommand(() -> { ... })
```

### Scheduling a Command

- means telling WPILib to actually run it

Examples:

```java
button.onTrue(cmd)        // binding to a Trigger
subsystem.setDefaultCommand(cmd)
```

## Creating a Command Object: Example

```java
Commands.runOnce(() -> intake.retract(), intake)
```

- `Commands.runOnce(...)`: Creates a command that runs once, then ends immediately
- `() -> intake.retract()`: An anonymous function (lambda) that calls the `retract()` method on the `intake` subsystem
- `intake`: Specifies the subsystem this command requires (ensures only one command controls it at a time)

> This does **not** run the command. Pass it into something like `intake.setDefaultCommand()` to schedule.

## Commands and Method Chaining

- Complex commands can be built using **method chaining**
- Method chaining: calling methods on the return values of other methods
  (in this case, Command objects)
- You don’t need to memorize syntax now: just understand that complex behavior can be chained together.

Example:

```java
Commands.runOnce(() -> shooter.spinUp(), shooter) 
        .andThen(Commands.waitSeconds(2))
        .andThen(Commands.runOnce(() -> shooter.fire(), shooter));
```

What this Command does:

- Starts by spinning up the shooter wheels
- Waits 2 seconds for the wheels to reach speed
- Then fires once

It uses method chaining (specifically `.andThen()`) to run these actions one after the other.

## Command Factories

- Instead of creating commands inline everywhere, we often write **methods that return Command objects**
- These are called **command factories**
  - Keeps code organized and reusable
  - Placed inside the Subsystem class (if specific) or a class inside the `commands/` folder

Example (inside a `Climber` subsystem):

```java
public Command readyClimb() {
  return Commands.runOnce(
      // lambdas with more than one expression should be wrapped in curly braces {}
      () -> {
        if (climbIsReady()) climbState = ClimbState.PULL;
      },
      this);
}
```

Usage (in `RobotContainer`):

```java
driverController.a().onTrue(climber.readyClimb());
```

## Subsystems

- Represent robot parts like drivetrain, shooter, climber
- Own the hardware (motors, sensors)
  - Responsible for converting abstract Commands into real motor actions
- Expose methods that Commands use to control the robot
  - E.g. `elevator.goToPosition()`

> More details in the next lesson

## Code Structure Tour

Let’s trace through how **input** (button) turns into **output** (motor) in our wrist robot code.

See: the [971-robot-2025](https://github.com/frc971/971-robot-2025/tree/main) repo.

## Task for This Lesson

- Create a **command factory method** inside the `Climber` subsystem
- Bind it to the **A button** on the joystick
- The command should print `"Climb starting"` when A is pressed
- Test out your code in a simulation

> A template project is provided for you [here (TODO)]()
