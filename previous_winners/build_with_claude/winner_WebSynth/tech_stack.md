# Tech Stack - WebSynth.ai

## Frontend
- **Next.js** - React framework with SSR
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework

## Backend
- **Python** - Core backend language

## AI/ML Stack
- **Claude (Anthropic)** - Primary LLM for code generation
- **LangChain** - Agent orchestration framework
- **HuggingFace** - Additional ML models/embeddings

## Database & Vector Search
- **InterSystems IRIS** - SQL database with vector search
- **VectorSearch** - For grounded content generation (reducing hallucination)

## Infrastructure
- **Docker** - Containerization
- **Web Containers** - Dynamic web development environments

## Agentic Architecture

```
User Input --> Project Manager Agent
                    |
              Programmer Agent
                    |
               Tester Agent
                    |
              Final Output
```

Each agent evaluates the previous agent's work, creating a quality assurance loop.

## Key Technical Decisions

1. **Multi-Agent over Single-Agent**: More robust outputs through self-evaluation
2. **Next.js**: Server-side rendering for better performance
3. **InterSystems IRIS**: Sponsor technology + vector search for RAG
4. **Docker**: Production-ready deployment from day one
5. **LangChain**: Industry-standard agent orchestration

## Resources Used
- **Anthropic Claude API credits** - Primary resource
- **InterSystems IRIS** - Free tier for hackathon
- **HuggingFace** - Free models/embeddings

## Lessons for ICHack 2026
- Multi-agent architectures impress judges
- Integrate sponsor technologies when possible
- Focus on reducing hallucination (RAG, VectorSearch)
- Show production readiness (Docker, proper infrastructure)
