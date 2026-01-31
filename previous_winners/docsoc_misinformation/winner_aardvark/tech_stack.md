# Tech Stack - Aardvark.ai

## Frontend
- **React** - UI framework
- **JavaScript** - Primary language
- **CSS** - Styling
- **Chrome Extension** - Browser integration

## Backend
- **Python** - Backend language
- **Firebase** - Real-time database and authentication

## AI/ML
- **Google Gemini** - AI analysis
- **Anthropic Claude** - AI analysis

## Data
- **JSON** - Data interchange format
- **Firebase Realtime DB** - Community data synchronization

## Architecture

```
Chrome Extension (React)
         |
    Text Selection
         |
    Firebase (Real-time)
         |
  +------+------+
  |             |
Gemini       Claude
  |             |
  +------+------+
         |
  Aggregated Analysis
         |
  Community Discussion
```

## Key Technical Decisions

1. **Dual AI Models**: Gemini + Claude provides redundancy and comparison
2. **Firebase**: Real-time sync is essential for community features
3. **Chrome Extension**: Universal access to any website
4. **React**: Component-based UI for complex annotation interface

## Resources Used
- **Claude API credits** - For AI analysis
- **Google Gemini** - Additional AI analysis
- **Firebase** - Free tier sufficient for hackathon

## Why Dual AI?

Using both Gemini and Claude:
- Cross-verification of AI responses
- Different model strengths for different content
- Shows technical sophistication to judges
- Fallback if one API has issues

## Lessons for ICHack 2026

1. **Solo developers can win**: Focus beats team size
2. **Community features**: Human-in-the-loop adds credibility
3. **Multiple AI models**: Shows depth and provides redundancy
4. **Firebase is powerful**: Real-time sync out of the box
5. **Browser extensions work**: Good platform for misinformation tools

## Technical Architecture Benefits

| Component | Benefit |
|-----------|---------|
| Chrome Extension | Works on any website |
| Firebase | Real-time community sync |
| Dual AI | Cross-verification |
| React | Clean, maintainable UI |
