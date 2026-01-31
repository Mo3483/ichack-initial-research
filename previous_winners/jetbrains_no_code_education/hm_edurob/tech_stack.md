# Tech Stack - EduRob

## AI & Machine Learning
- **OpenAI GPT** - Natural language understanding and generation
- **Google Dialogflow** - Conversational AI and intent recognition

## Hardware
- **Raspberry Pi** or **Arduino** - Microcontroller options
- **Actuators** - For robot movement
- **Sensors** - For environmental awareness

## Frontend
- **React** - Web interface
- **Next.js** - React framework
- **Flutter** - Mobile app for cross-platform support

## Backend
- **FastAPI** - Python web framework
- **Python** - Core backend language

## Infrastructure
- **Firebase** - Real-time database and authentication
- **AWS** - Cloud computing and scaling

## Architecture

```
Student Interface (React/Flutter)
           |
       FastAPI Backend
           |
    +------+------+
    |             |
 OpenAI GPT   Dialogflow
    |             |
    +------+------+
           |
    Robot Controller
    (Raspberry Pi/Arduino)
           |
    Actuators & Sensors
```

## Key Technical Decisions

1. **Dual AI Systems**: GPT for content, Dialogflow for conversation flow
2. **Cross-Platform**: Web (React/Next.js) + Mobile (Flutter)
3. **FastAPI**: Modern, fast Python framework with good async support
4. **Firebase + AWS**: Scalable cloud infrastructure

## Resources Used
- OpenAI API credits
- Google Cloud (Dialogflow)
- Firebase free tier
- AWS free tier
- Hardware components (Raspberry Pi/Arduino)

## Lessons for ICHack 2026

1. **Dual-track potential**: One project can win multiple HMs
2. **Hardware adds complexity**: Budget extra time for integration
3. **Multiple AI systems**: Combining GPT + Dialogflow shows depth
4. **Scope management**: Ambitious projects need tight scoping
5. **Cross-platform**: Shows production thinking but adds development time
