# Eshaan Savanur: Collaborations

These are all the projects I've collaborated on where I don't own the repository. Each project has its own collaborations, but I mainly worked on microcontroller code, CV and AI training, and the software+hardware layer.

| Project | Repo | Owner | Collaborators |
| --- | --- | --- | --- |
| FTC #18466 Mastermindz, 2025–26 | [Mastermindz-2025-2026-Decode](https://github.com/Mastermindz-Team-18466/Mastermindz-2025-2026-Decode) | [Mastermindz FTC #18466](https://github.com/Mastermindz-Team-18466) | Mastermindz team |
| FTC #18466 Mastermindz, 2024–25 | [Mastermindz-2024-2025-IntoTheDeep](https://github.com/Mastermindz-Team-18466/Mastermindz-2024-2025-IntoTheDeep) | Mastermindz FTC #18466 | Mastermindz team |
| VEX coaxial swerve drivetrain | [superiorcave/VexSwerve](https://github.com/superiorcave/VexSwerve) | Prasham Yadothare | Prasham Yadothare, Vihan Pillay, Yashmit Sunkara, Riddhish Saravanan |
| PokerLenz: AI poker glasses + watch | [superiorcave/PokerLenz](https://github.com/superiorcave/PokerLenz) | Prasham Yadothare | Prasham Yadothare, Rohan Devnani, Yashmit Sunkara |
| Spatial Management: RSSI Wi-Fi tracker | [superiorcave/SpatialManagement](https://github.com/superiorcave/SpatialManagement) | Prasham Yadothare | Prasham Yadothare, Rohan Devnani, Yashmit Sunkara |
| Poker-playing robot arm | [superiorcave/HackClubPrototypePokerRobot](https://github.com/superiorcave/HackClubPrototypePokerRobot) | Prasham Yadothare | Prasham Yadothare, Nachu Thenappan |

## FTC #18466 Mastermindz

FTC robots for the 2024–25 (Into the Deep) and 2025–26 (Decode) seasons, including a coaxial swerve drivetrain and a flywheel shooter.

On the code in these repos, I only helped with pseudocode, state machine and auton brainstorming, and fixes for the hardware and software implementation. My main role on the team was CAD/Mechanical Design Lead, and that design work lives in Onshape, not here.

## VEX coaxial swerve drivetrain

A VEX coaxial swerve drivetrain from 10th grade, built before the FTC swerve. The code was originally kept in Google Docs and is being moved into a repo now.

My part: the design of each swerve pod, the programming and tuning of each pod, and the early brainstorming for the code.

## PokerLenz: AI poker glasses + watch

StangHacks '26, Most Technical. A poker assistant built into a pair of glasses and a watch. A camera on the Omi Glasses streams what the wearer sees to a custom-trained YOLOv5 card-detection model, and an ESP32-based watch attachment shows the suggested move.

My part: I trained the card-detection model from open-source card datasets during the hackathon, and I sped up the image-stream loop over the ESP32's local network.

Credits: the glasses hardware is the Omi Glasses, and the training data came from open-source card datasets.

## Spatial Management: RSSI Wi-Fi tracker

Los Altos Hacks, 3rd place. Indoor tracking without GPS. ESP32-C3 anchors measure Wi-Fi signal strength (RSSI) from tags and relay distances over MQTT. A Python server then calculates positions by least-squares trilateration and smooths them with a Kalman filter. Tags also carry OLED displays, NFC, and an IMU for a danger-detection system.

My part: the microcontroller code and the software-hardware layer connecting the ESP32 anchors and tags to the tracking server.

## Poker-playing robot arm

A robot arm that plays poker against a person. Cameras and a YOLOv5 model read its cards. It decides to check, raise, or match from its odds and the cards on the table. Then it draws cards and places chips using six FeeTech STS3215 servos, controlled through our own programs instead of the standard library.

My part: the CV and AI training for card detection, and the microcontroller side, including the ESP32 web server that runs the chip dispenser.

Credits: built on the open-source SO-Arm101 arm with a Waveshare bus servo adapter, and the YOLOv5 model was trained on AMD's cloud GPUs.
