# Tech Stack - Causalitree

## Frontend
- **React** - UI framework
- **TypeScript** - Type-safe JavaScript (inferred from modern React setup)

## Backend
- **Flask** (Python) - Web framework
- **Python** - Core backend language

## AI/ML Components
- **OpenAI GPT Models** - For generating causal chains and predictions

## Web Scraping
- **requests** - HTTP library for Python
- **BeautifulSoup** - HTML parsing library
- **Custom Google Search Engine** - For finding relevant news articles

## Key Architectural Decisions

1. **React + Flask**: Classic hackathon stack - fast to develop, well-documented
2. **OpenAI over other LLMs**: Likely provided credits or most familiar to team
3. **Custom Google Search**: Workaround for Google News scraping restrictions
4. **BeautifulSoup**: Reliable, well-known scraping library

## Resources Used
- OpenAI API credits (for GPT models)
- Google Custom Search API

## Potential Improvements
- Move to Claude for potentially better reasoning on causal chains
- Add vector database for caching/retrieving similar event chains
- Implement more sophisticated date extraction for articles
