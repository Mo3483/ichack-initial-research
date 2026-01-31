# Tech Stack - Braille Reader

## Frontend
- **React** - UI framework
- **JavaScript** - Frontend language

## Backend
- **Django** - Python web framework
- **Python** - Core backend language

## AI/ML Stack
- **Anthropic Claude** - For character imputation and text processing
- **Angelina** - Specialized Braille image to Roman letter converter

## Text-to-Speech
- **ElevenLabs** - AI voice synthesis
- **Google TTS** - Text-to-speech fallback

## Hardware
- **Raspberry Pi** - Edge computing device
- **USB Webcam** - Image capture
- **Bluetooth/Wired Speakers** - Audio output

## Libraries
- **OpenCV** - Computer vision
- **GPIOZero** - Raspberry Pi GPIO control
- **python-dotenv** - Environment management

## Pipeline Architecture

```
Camera (USB Webcam)
       |
  Raspberry Pi
       |
  Angelina API (Braille OCR)
       |
  Claude API (Imputation)
       |
  ElevenLabs/Google TTS
       |
  Audio Output (Speakers)
```

## Key Technical Decisions

1. **Angelina + Claude Pipeline**: Angelina does rough OCR, Claude cleans up errors
2. **Django over Flask**: More batteries-included for complex backend
3. **Dual TTS**: ElevenLabs for quality, Google TTS as fallback
4. **Raspberry Pi**: Portable, affordable edge device

## Resources Used
- **Anthropic Claude API credits** - For imputation
- **ElevenLabs tokens** - For premium voice synthesis
- **Google TTS** - Free tier for basic speech
- **Angelina API** - Braille recognition service

## Lessons for ICHack 2026
- Hardware projects can win if well-integrated
- Accessibility is a strong theme
- Pipeline approaches (multiple APIs) can be powerful
- Always have fallbacks (Google TTS backup)
