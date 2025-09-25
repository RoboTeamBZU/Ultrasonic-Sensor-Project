🔹 Introduction

This repository documents the use of HC-SR04 ultrasonic sensors in our WRO Future Engineers robot.
The ultrasonic sensor allows the robot to measure distances and detect obstacles, which is essential for safe and efficient navigation during the competition.

🔹 Features

Measurement range: 2 cm – 400 cm

Accuracy: ~3 mm

Simple GPIO interface (Trigger + Echo pins)

Real-time distance detection

🔹 Usage in WRO Robot

Obstacle Avoidance: Detects and prevents collisions.

Wall Following: Maintains set distance from barriers.

Alignment: Helps the robot position itself correctly in zones.

🔹 Example Usage

Run a test script:

python examples/ultrasonic_test.py


Example output:

Distance: 23.5 cm
Distance: 24.0 cm
Distance: 23.8 cm


🔹 Future Work

Add multiple sensors for 360° obstacle detection.

Implement sensor fusion with IMU for better navigation.

Optimize response speed for high-speed driving.
