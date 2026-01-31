# Recommended Tech Stacks for ICHack 2026

Based on analysis of ICHack 25 winners, here are optimized tech stacks for different track types.

## Track-Specific Recommendations

### 1. Build with Claude (Anthropic Track)

**What Judges Want:**
- Creative use of Claude's capabilities
- Multi-agent architectures
- Production-quality code
- Clear value proposition

**Winning Stack (WebSynth):**
```
Frontend: Next.js + TypeScript + Tailwind CSS
Backend:  Python
AI:       Claude + LangChain/LangGraph
Database: InterSystems IRIS (vector search)
Infra:    Docker
```

**Key Success Factors:**
- Multi-agent workflow (Project Manager, Programmer, Tester)
- RAG to reduce hallucination
- Clean, interactive UI
- Scalable infrastructure

---

### 2. Chain of Events / Simulation Track

**What Judges Want:**
- Complex scenario modeling
- Clear visualization
- Real-world applicability
- Technical sophistication

**Winning Stack (Actually Effective Altruism):**
```
Frontend: Svelte + SvelteKit + TypeScript + SkeletonUI
Backend:  Flask (Python)
AI:       LLM + RAG with web scraping
Algorithm: Beam search for decision space
Visual:   Bidirectional graph visualization
```

**Key Success Factors:**
- Controlled exploration algorithm (not naive exponential)
- Web-grounded facts (scraping + vector DB)
- Interactive decision tree visualization

---

### 3. AI Decision Making (Helsing Track)

**What Judges Want:**
- Clear decision support capability
- Real-world business/defense application
- Impressive visualization
- Technical depth

**Winning Stack (Cascade):**
```
Frontend: React + TypeScript + 3D Globe
Backend:  Python
AI:       LLMs + RAG
Database: InterSystems IRIS
Data:     Web scraping for real-time data
Infra:    Docker
```

**Key Success Factors:**
- 3D visualization (globe showing risks)
- Enterprise focus (supply chain)
- Speed optimization for demos
- Dedicated frontend/product person

---

### 4. No-Code/Low-Code Education (JetBrains Track)

**What Judges Want:**
- Gamification
- Accessibility for beginners
- Clear educational value
- Engaging experience

**Winning Stack (Race2Code):**
```
Frontend: React + Vite
AI:       Conversational mentor (Claude/OpenAI)
Visual:   Pixel art + animations
Game:     Fill-in-blank + multiple choice mechanics
```

**Key Success Factors:**
- Fun gamification (racing metaphor)
- AI mentor for personalized help
- Visual polish (pixel art)
- Low barrier to entry

---

### 5. Novel Research (DoCSoc Track)

**What Judges Want:**
- Genuinely innovative approach
- Research-quality architecture
- Technical sophistication
- Clear contribution

**Winning Stack (VisuMath):**
```
Frontend: React + Next.js + Tailwind + TypeScript
Backend:  Python
AI:       Claude + LangGraph + LangSmith
Video:    Manim API
Database: DynamoDB + Redis + Pinecone
Storage:  AWS S3
```

**Key Success Factors:**
- Multi-stage agentic system with critique loops
- Domain expertise (Manim for math)
- Observability (LangSmith)
- Multiple integrated services

---

### 6. Hardware (DoCSoc Track)

**What Judges Want:**
- Working physical prototype
- Multiple sensor integration
- Modern AI/ML
- Practical application

**Winning Stack (SeeTrue):**
```
Controller: ESP32
Sensors:    Ultrasonic + MPU-9250 (IMU) + Camera
AI:         YOLOv9 (object detection)
Languages:  C++ (embedded) + Python (ML)
Design:     CAD for 3D printing
Output:     Haptic feedback (vibration motors)
```

**Key Success Factors:**
- Multiple sensor types
- State-of-the-art AI (YOLOv9)
- Wearable form factor
- Clear accessibility impact

---

### 7. Accessibility (DoCSoc Track)

**What Judges Want:**
- Real impact for disabled users
- Practical deployment
- Clear independence benefits
- Working demo

**Winning Stack (Seen_ary):**
```
Frontend: React Native (mobile)
Backend:  Django (Python)
Core:     Computer vision
Platform: iOS + Android
```

**Key Success Factors:**
- Mobile-first (uses existing phones)
- Independence focus (not just "help")
- Cross-platform (React Native)
- Small, focused team (2 people)

---

### 8. Misinformation (DoCSoc Track)

**What Judges Want:**
- Community/human verification
- AI-powered analysis
- Interactive features
- Universal applicability

**Winning Stack (Aardvark.ai):**
```
Frontend: React + Chrome Extension
Backend:  Python
Database: Firebase (real-time)
AI:       Claude + Gemini (dual)
Data:     JSON
```

**Key Success Factors:**
- Community discussion features
- Multiple AI models (cross-verification)
- Real-time Firebase sync
- Works on any website

---

## Universal Recommendations

### Must-Have Tools
1. **Git + GitHub** - Version control, show judges your code
2. **Docker** - Containerize everything for reliable demos
3. **Vercel/Netlify** - Quick frontend deployment
4. **Postman/Insomnia** - API testing

### Pre-Event Checklist
- [ ] Claude API key and test project
- [ ] InterSystems IRIS Docker running locally
- [ ] Firebase project created
- [ ] AWS account with free tier
- [ ] All SDKs installed and tested
- [ ] Basic project templates ready

### Team Role Recommendations
Based on winning teams:
- **2-person team**: Generalists who can do everything
- **3-4 person team**: Frontend, Backend, AI specialist
- **5-6 person team**: Frontend, Backend, AI, Hardware (if needed), Product/Demo person

### Demo Preparation
1. Have backup slides if live demo fails
2. Practice 2-minute pitch
3. Know your technical depth for Q&A
4. Show measurable impact if possible
