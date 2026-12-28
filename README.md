# Line-Following Robot (Arduino)

Arduino firmware for a two-motor robot that follows a black line with five infrared sensors and handles junctions.
Built at NUST College of E&ME (2023) with Laiba Jabbar and Muneeb Arshad.

> **New in 2026:** [line-follower-firmware](https://github.com/Azlaan20/line-follower-firmware) is a new program for this robot by Azlaan Ranjha, developed with AI-assisted programming tools, with a simulator, tests and a [browser demo](https://azlaan20.github.io/line-follower-firmware/). This repository stays as it was in 2023.

![Three positions of the robot on a line and the wheel speeds that follow](docs/diagram.webp)

*Drawing of the steering, no photo of the robot.*

## How it works

Five IR sensors (two left, centre, two right) are read every loop and mapped to a state; each state sets the PWM duty of the two motors through the motor driver.

| State | Sensor pattern | Action |
|---|---|---|
| Straight | centre on the line | both motors at default speed |
| Slight left/right | inner side sensor on the line | slow one side |
| Sharp left/right | outer sensor on the line | pivot at higher speed |
| Plus / side junction | all or one side fully on the line | junction handling for the track |

Counters for double and triple line crossings let the robot keep its place on tracks with parallel lines.
The two sketches use the same controller, tuned for the left and the right track of the course.

## Limits

- The route and the waiting times are fixed in the code, one sketch per track.
- The program has no stop: if the line ends, the robot drives on. The new firmware from 2026 changes both.

## Hardware

Arduino board, dual motor driver (H-bridge), two TT gear motors, five infrared sensors.

## Files

```
Github Code/Left_Track_Code/Left_Track_Code.ino     version for the left track
Github Code/Right_Track_Code/Right_Track_Code.ino   version for the right track
```

Upload either sketch with the Arduino IDE. Pin assignments and speed constants are defined at the top of each file.

Two videos of the robot on the track exist and can be shown on request.

## Licence

No licence has been chosen, because the coursework has three authors. Please ask before reusing the code.
