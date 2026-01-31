# Available Tech & Resources at ICHack 25

This document compiles all resources, APIs, credits, and tools that were available to teams at ICHack 2025, based on analysis of winning projects and sponsor involvement.

## Confirmed Sponsor-Provided Resources

### 1. Anthropic - Claude API Credits

**Confirmation Level:** CONFIRMED (Sponsor track + multiple winning projects)

The "Build with Claude" track was a major sponsor category, and Claude was used extensively:

**Projects Using Claude:**
- WebSynth.ai (Winner - Build with Claude)
- Braille Reader (HM - Build with Claude)
- SimCQC (Claude for NL to simulation parameters)
- Access Now (Claude for image descriptions)
- BiasGuard (Claude for bias detection)
- Aardvark.ai (Claude + Gemini)
- VisuMath (Claude for code generation)
- Cascade (LLMs with RAG)

**Likely Credit Amount:** Based on typical hackathon sponsorships, expect $50-200 in API credits per team.

**How to Use:**
```python
from anthropic import Anthropic

client = Anthropic(api_key="your-api-key")

message = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Your prompt here"}
    ]
)
```

---

### 2. InterSystems IRIS - Database with Vector Search

**Confirmation Level:** CONFIRMED (Sponsor + workshop materials available)

InterSystems provided IRIS database with built-in vector search capabilities.

**Projects Using IRIS:**
- WebSynth.ai (VectorSearch for reducing hallucination)
- Cascade (IRIS RAG implementation)

**Key Features:**
- Native VECTOR datatype in SQL
- SIMD-optimized similarity functions
- Python integration via LangChain or LlamaIndex
- Docker deployment

**Quick Setup:**
```bash
docker run -d --name iris-comm -p 1972:1972 -p 52773:52773 \
  -e IRIS_PASSWORD=demo -e IRIS_USERNAME=demo \
  intersystemsdc/iris-community:latest
```

**Workshop Materials:** https://github.com/intersystems-community/hackathon-2024

**Use Cases:**
- RAG applications
- Semantic search
- Reducing LLM hallucination with grounded facts

---

### 3. OpenAI - GPT API Credits

**Confirmation Level:** LIKELY (Multiple projects used OpenAI)

**Projects Using OpenAI:**
- Causalitree (GPT models for event chain generation)
- EduRob (OpenAI GPT for tutoring)

**Typical Credit Amount:** $50-100 per team

---

### 4. Google Cloud Services

**Confirmation Level:** LIKELY (Multiple projects used Google services)

**Services Used:**
- **Dialogflow** - Conversational AI (EduRob)
- **Gemini** - AI analysis (Aardvark.ai)
- **Google TTS** - Text-to-speech (Braille Reader)
- **Custom Search API** - Web search (Causalitree)

---

### 5. ElevenLabs - Voice Synthesis

**Confirmation Level:** CONFIRMED (Used by Braille Reader)

Premium AI voice synthesis for natural-sounding speech output.

**Projects Using ElevenLabs:**
- Braille Reader (for accessibility audio output)

---

## Free Tier Services (Available to All)

### Firebase
- Real-time database
- Authentication
- Hosting
- Used by: Aardvark.ai, EduRob

### AWS Free Tier
- S3 storage
- DynamoDB
- Lambda
- Used by: VisuMath, EduRob

### Pinecone
- Vector database
- Free tier for hackathons
- Used by: VisuMath

### Redis
- Caching
- Session management
- Used by: VisuMath

---

## Hardware Resources

### Provided/Available Hardware
Based on winning projects, teams had access to:

1. **Raspberry Pi** - Multiple projects (Braille Reader, EduRob, SeeTrue)
2. **Arduino** - Alternative microcontroller option (EduRob)
3. **ESP32** - WiFi-enabled microcontroller (SeeTrue)
4. **RP2040** - Raspberry Pi Pico chip (CMPRSON NN)
5. **Sensors** - Ultrasonic, IMU, cameras
6. **Actuators** - Motors, servos for robotics

### DoCSoc Hardware Prize
The Hardware track prizes included:
- Bambu Lab R1 Mini 3D Printer
- Raspberry Pi Starter Kit

This suggests hardware resources were available for prototyping.

---

## Development Tools & Frameworks

### AI/ML Frameworks (Free/Open Source)
- **LangChain** - Agent orchestration
- **LangGraph** - Advanced agent workflows
- **LangSmith** - AI observability
- **PyTorch** - Deep learning
- **YOLOv9** - Object detection
- **Manim** - Mathematical animation

### Frontend Frameworks
- React / Next.js (most popular)
- Svelte / SvelteKit
- Flutter (mobile)

### Backend Frameworks
- Flask (Python) - most popular
- FastAPI (Python)
- Django (Python)
- Ktor (Kotlin)

---

## Workshops & Support

ICHack 2025 featured:
- **Sponsor Talks** - Technical presentations from sponsors
- **Workshops** - Hands-on tutorials
- **Mentor Support** - Slack/Discord channels for sponsor help
- **Helsing Rust Talk** - 100+ attendees for Rust macros presentation

---

## Recommendations for ICHack 2026

### Must-Have Preparations

1. **Anthropic Claude Account** - Set up before the event
2. **InterSystems IRIS Docker** - Test locally before hackathon
3. **OpenAI Account** - Backup for Claude
4. **Firebase Project** - Quick real-time DB setup
5. **AWS Account** - Free tier for storage/compute

### Tech Stack Recommendations

Based on winning projects:

**For AI/LLM Projects:**
```
Frontend: Next.js + TypeScript + Tailwind
Backend: Python + Flask/FastAPI
AI: Claude + LangChain/LangGraph
Database: InterSystems IRIS (vector) + Firebase (real-time)
```

**For Hardware Projects:**
```
Microcontroller: ESP32 (WiFi) or Raspberry Pi (compute)
CV/ML: YOLOv9 or similar
Languages: C++ (embedded) + Python (high-level)
```

**For Education/Gamification:**
```
Frontend: React + Vite
Backend: Minimal (Firebase or serverless)
AI: Claude for explanations
Visual: Custom pixel art / animations
```

---

## Key Insights from Winners

1. **RAG is essential** - Multiple winners used vector search to reduce hallucination
2. **Multi-agent architectures impress** - WebSynth's 3-agent system won Build with Claude
3. **Sponsor tech integration matters** - Using IRIS helped multiple projects
4. **Visualization wins demos** - 3D globes, animations, pixel art stand out
5. **Social impact resonates** - Accessibility and education themes performed well
6. **Small teams can win** - Solo developer won Misinformation track
