# Tech Stack - CMPRSON NN FOR RP2040

## Training & Development
- **Python** - Model design and training
- **PyTorch** - Deep learning framework

## Deployment
- **C++** - Embedded implementation
- **RP2040** - Target microcontroller (Raspberry Pi Pico chip)

## Pipeline

```
Model Design (Python)
       |
Training (PyTorch)
       |
Quantization (Python)
       |
C++ Export
       |
RP2040 Deployment
       |
Snake Game Demo
```

## Key Technical Decisions

1. **PyTorch for Training**: Industry standard, good quantization support
2. **C++ for Embedded**: Performance-critical deployment
3. **RP2040 Target**: Popular, affordable microcontroller
4. **Quantization**: Essential for fitting models in limited memory
5. **Snake Demo**: Visual proof that the NN works

## RP2040 Specifications
- Dual ARM Cortex-M0+ @ 133MHz
- 264KB SRAM
- No GPU
- Very low power consumption

## Resources Used
- PyTorch (free, open source)
- RP2040 hardware
- Standard compute for training

## Why This Is "Novel Research"

1. **Edge ML**: Running DNNs on microcontrollers is active research area
2. **Quantization**: Model compression for constrained devices
3. **Full Pipeline**: End-to-end from training to deployment
4. **Multiple Weight Configs**: Shows understanding of accuracy/size tradeoffs

## Lessons for ICHack 2026

1. **Hardware projects stand out**: Physical demos are memorable
2. **Small teams can win HM**: 3-person team competed effectively
3. **Niche is good**: "NN on RP2040" is specific and clear
4. **Working demo essential**: Snake game proves it works
5. **Edge ML is hot topic**: Aligns with industry trends

## Potential Extensions
- More complex models (CNNs for vision)
- Different microcontrollers (ESP32, STM32)
- Real-world applications (gesture recognition, anomaly detection)
- Model optimization techniques (pruning, knowledge distillation)
