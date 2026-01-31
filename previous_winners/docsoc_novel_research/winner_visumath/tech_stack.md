# Tech Stack - VisuMath

## Frontend
- **React** - UI framework
- **Next.js** - React framework with SSR
- **Tailwind CSS** - Utility-first styling
- **TypeScript** - Type-safe JavaScript

## Backend
- **Python** - Core backend language

## AI/ML Stack
- **Claude (Anthropic)** - Primary LLM for code generation
- **LangGraph** - Agentic AI orchestration (more advanced than LangChain)
- **LangSmith** - Observability and monitoring for AI pipelines

## Video Generation
- **Manim API** - Mathematical animation library (used by 3Blue1Brown)

## Infrastructure
- **Amazon S3** - File storage for generated videos
- **Amazon DynamoDB** - NoSQL database
- **Redis** - Caching and session management
- **Pinecone** - Vector embeddings for similarity search

## Agentic Pipeline Architecture

```
User Prompt
     |
High-Level Video Planner (Claude + LangGraph)
     |
Scene Planner
     |
Scene Critiquer <---> Scene Code Generator
     |                      |
     +---- Feedback Loop ---+
     |
Manim Code Execution
     |
Video Output + Interactive Playground
     |
S3 Storage + Community Gallery
```

## Key Technical Decisions

1. **LangGraph over LangChain**: More sophisticated agent orchestration
2. **LangSmith**: Production-grade observability for debugging AI pipelines
3. **Manim**: Industry-standard math visualization (3Blue1Brown uses this)
4. **Multi-stage critique**: Self-improving code generation
5. **Pinecone**: Vector search for similar visualizations
6. **AWS Infrastructure**: Production-ready cloud setup

## Resources Used
- **Claude API credits** - Primary LLM
- **AWS Free Tier** - S3, DynamoDB
- **Pinecone** - Free tier for vector search
- **Redis** - For caching
- **Manim** - Open source

## Lessons for ICHack 2026

1. **Novel Research = Novel Architecture**: Multi-stage agentic systems impress judges
2. **LangGraph > LangChain**: Shows awareness of cutting-edge tools
3. **Critique loops matter**: Self-improving systems are more reliable
4. **Observability (LangSmith)**: Shows production thinking
5. **Domain expertise**: Manim for math shows specialized knowledge
6. **Separate frontend/backend repos**: Good team organization

## Why This Is "Novel Research"

- Multi-stage agentic AI with critique loops
- Automated mathematical visualization (hard problem)
- Integration of multiple AI services in coordinated pipeline
- Self-improving code generation through feedback
