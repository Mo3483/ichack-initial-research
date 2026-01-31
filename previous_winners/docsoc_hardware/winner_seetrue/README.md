# SeeTrue

**Track:** DoCSoc - Hardware
**Prize:** Winner (Bambu Lab R1 Mini 3D Printer + Raspberry Pi Starter Kit)
**Devpost:** https://devpost.com/software/seetrue
**GitHub:** https://github.com/Dominus11/IC_Hack_2025

## Project Overview

SeeTrue is a mobility assistance system designed for visually impaired individuals that uses ultrasonic sensors, a gyroscope, and computer vision (YOLOv9) to provide real-time haptic feedback through a wearable glove and walking stick attachment.

## What It Does

1. **Obstacle Detection**: Ultrasonic sensors for proximity detection
2. **Computer Vision**: YOLOv9 model for object identification
3. **Haptic Feedback**: Vibration motors in wearable glove
4. **Dual Coverage**: Detects obstacles above AND below waist level
5. **WiFi Data Transmission**: Camera data sent to ESP32 for processing

## Why It Succeeded

1. **Complete Hardware Solution**: Glove + walking stick attachment is holistic approach
2. **Multiple Sensor Types**: Ultrasonic + gyroscope + camera shows hardware depth
3. **Modern AI**: YOLOv9 is state-of-the-art object detection
4. **Practical Impact**: Addresses real need for visually impaired mobility
5. **Cost-Effective**: Alternative to expensive commercial solutions
6. **Working Demo**: Physical prototype that functions

## Why This Won Over HM

- More comprehensive hardware integration (multiple sensor types)
- YOLOv9 is cutting-edge computer vision
- Cleaner wearable form factor (glove + stick)
- Dual coverage (above/below waist) shows thoroughness

## Team Members

- Eden Cheung
- Leo Lu
- Jessy Mazuki
- Yeo Dragonier23
- Justin Leung
- Sarath Roshin-Saran

## Challenges Faced

- Limited YOLOv9 labels restricting indoor-only operation
- WiFi data transmission issues between camera and ESP32
- Motor control calibration for consistent haptic feedback

## Hardware Build Process

1. Constructed circuitry for components
2. Developed distance measurements using ultrasonic sensors
3. Integrated and tested YOLOv9 model
4. Encoded and transmitted camera data via WiFi
5. Assembled final wearable product
