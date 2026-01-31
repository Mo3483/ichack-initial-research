# Tech Stack - SeeTrue

## Languages
- **C++** - Embedded systems programming
- **Python** - ML model and high-level logic
- **Zsh** - Scripting/automation

## Hardware Components
- **ESP32** - Main microcontroller
- **MPU-9250** - 9-axis gyroscope/accelerometer/magnetometer
- **Ultrasonic Sensors** - Distance measurement
- **Camera Module** - For computer vision
- **Vibration Motors** - Haptic feedback
- **Battery/Power System** - Portable operation

## AI/ML
- **YOLOv9** - State-of-the-art object detection model

## Design
- **CAD** - For physical construction and 3D printing

## Architecture

```
Camera Module
     |
 WiFi Transmission
     |
ESP32 (Main Controller)
     |
  +--+--+
  |     |
YOLOv9 Ultrasonic + MPU-9250
  |     |
  +--+--+
     |
Haptic Feedback (Vibration Motors)
     |
Wearable (Glove + Walking Stick)
```

## Key Technical Decisions

1. **ESP32 over Arduino**: More powerful, built-in WiFi
2. **YOLOv9**: Latest YOLO version for best accuracy/speed tradeoff
3. **Multiple Sensor Types**: Redundancy and comprehensive coverage
4. **Haptic over Audio**: Non-intrusive feedback that doesn't block hearing
5. **Wearable Form Factor**: Practical for daily use

## Resources Used
- ESP32 development board
- Ultrasonic sensor modules (HC-SR04 or similar)
- MPU-9250 IMU
- Camera module (likely ESP32-CAM or similar)
- Vibration motors
- 3D printing for enclosures
- YOLOv9 (open source)

## Lessons for ICHack 2026

1. **Hardware track = physical demo**: Working prototype is essential
2. **Multiple sensors**: Shows hardware competence
3. **Modern ML**: Using YOLOv9 (latest) impresses judges
4. **Social impact**: Accessibility is compelling narrative
5. **Team size matters**: 6-person team could parallelize hardware/software
6. **WiFi challenges**: Expect connectivity issues, have fallbacks

## Technical Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| Limited YOLO labels | Focus on indoor environments |
| WiFi transmission delays | Optimize data encoding |
| Motor calibration | Iterative testing and tuning |
| Power management | Efficient sleep modes |
