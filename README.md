# Python Code Sharks — FLL Robot Control

Python-based competition robot code from the Sharks team. The program combines feedback control, robot movements, attachments and predefined mission trajectories.

## Architecture

| Component | Role |
| --- | --- |
| `MoverMotorPID` | Controls a motor toward an encoder position using PID |
| `VirarPID` | Uses yaw feedback to control heading changes |
| `Andar` | Robot translation |
| `Attachments` | Mechanism and attachment actions |
| `Trajetorias` | Competition mission routines |

The main loop uses the color sensor to select predefined routines. A selected color is tracked to prevent the corresponding routine from running again during the same program session.

## Hardware and software

The source uses the LEGO SPIKE hub Python APIs (`hub`, `motor`, `motor_pair`, `motion_sensor`, `color_sensor`, and `runloop`). It is designed for a compatible robotics hub, not ordinary desktop CPython.

The drive motors are paired on ports **F and E**. The color selection sensor is on port **C**. Mechanism ports and motion settings are used inside the individual routines; check the source and your robot wiring before running.

## Configuration

The `CONFIG` dictionary near the top of the file defines parameters including the wheel circumference, turning gain and integral limit. These values depend on the physical robot and should not be reused unchanged on a different design.

## Usage

1. Read [FLL-Code-Sharks](FLL-Code-Sharks) and copy the program into the compatible hub programming environment.
2. Check ports, units and direction conventions against your physical robot.
3. Test individual movement and attachment functions in a controlled area before attempting a full mission.
4. Re-tune feedback gains and verify repeatability on your specific robot.

**Note:** The mission trajectories are tuned for the original competition setup. They are provided as an example of robot programming, not as a universal autonomous program.
