# Tech Stack - Cascade

## Frontend
- **React** - UI framework
- **TypeScript** - Type-safe JavaScript
- **3D Globe Visualization** - For risk mapping display

## Backend
- **Python** - Core backend language

## AI/ML Stack
- **LLMs** - For analysis and natural language processing
- **InterSystems IRIS** - Database with vector search
- **RAG (Retrieval-Augmented Generation)** - For grounded responses

## Infrastructure
- **Docker** - Containerization

## Data Collection
- **Web Scraping** - For real-time data gathering (noted challenges with permissions)

## Architecture

```
Data Sources (Web Scraping)
           |
    Vector Database (IRIS)
           |
       LLM + RAG
           |
    Python Backend
           |
    React Frontend
           |
    3D Globe Visualization
```

## Key Technical Decisions

1. **InterSystems IRIS**: Leveraged sponsor technology for vector search capabilities
2. **3D Visualization**: Globe-based interface for intuitive risk understanding
3. **RAG Pattern**: Grounded AI responses with real-world data
4. **Docker**: Production-ready containerization
5. **TypeScript**: Type safety for complex frontend state

## Resources Used
- **LLM API credits** (Claude or OpenAI)
- **InterSystems IRIS** - Hackathon tier
- **Web scraping infrastructure**

## Lessons for ICHack 2026

1. **Visualization wins**: 3D globe is memorable and demo-friendly
2. **Sponsor tech integration**: Using IRIS showed engagement with sponsors
3. **Enterprise focus**: Real business problems resonate with corporate sponsors
4. **Speed optimization**: Fast responses matter for demos
5. **Dedicated roles**: Having a "Frontend & Product" person shows maturity

## Why Helsing Chose This

Helsing works on defense and enterprise AI - Cascade's supply chain risk analysis aligns with their mission of helping organizations make better decisions with AI. The commercial applicability and clear visualization made it a natural fit.
