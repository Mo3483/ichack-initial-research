# Tech Stack - Actually Effective Altruism

## Frontend
- **Svelte** - Reactive UI framework
- **SvelteKit** - Full-stack framework for Svelte
- **TypeScript** - Type-safe JavaScript
- **SkeletonUI** - UI component library for Svelte

## Backend
- **Flask** (Python) - Lightweight web framework
- **Python** - Core backend language

## AI/ML Components
- **Vector Database** - For RAG implementation
- **LLM Integration** - For scenario generation and analysis
- **Randomized Beam Search** - Custom algorithm for decision space exploration

## Data Collection
- **Google Web Scraping** - For grounding LLM responses with real-world data

## Key Architectural Decisions

1. **Svelte over React**: Likely chosen for better performance and simpler state management for complex visualization needs
2. **Flask over heavier frameworks**: Quick to prototype, sufficient for hackathon timeframe
3. **RAG with web scraping**: Critical for reducing hallucination in geopolitical scenarios where accuracy matters
4. **Beam search algorithm**: Novel approach to explore decision trees without exponential blowup

## Resources Used
- Anthropic Claude credits (presumed for LLM)
- Standard hackathon compute resources
