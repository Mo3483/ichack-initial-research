# Tech Stack - Access Now

## Languages
- **Kotlin** - Backend language (JVM)
- **TypeScript** - Frontend/extension language

## Backend
- **Ktor** - Kotlin web framework

## Frontend
- **Next.js** - React framework
- **Node.js** - JavaScript runtime

## AI
- **Claude (Anthropic)** - For generating image and link descriptions

## Browser Extension
- Chrome Extension APIs for DOM manipulation

## Architecture

```
Chrome Extension (TypeScript)
         |
    DOM Analysis
         |
 Ktor Backend (Kotlin)
         |
    Claude API
         |
 Generated Descriptions
         |
 Injected into DOM
         |
Screen Reader Accessible
```

## Key Technical Decisions

1. **Kotlin + Ktor**: Interesting choice - type-safe JVM backend
2. **Chrome Extension**: Direct DOM access for accessibility injection
3. **Claude for Descriptions**: High-quality, context-aware text generation
4. **Next.js**: For any web dashboard/configuration interface

## Resources Used
- **Claude API credits** - For description generation
- **Kotlin/Ktor** - Free, open source
- **Chrome Extension APIs** - Free

## Why Kotlin?

Unusual choice for hackathon (most use Python/JS). Possible reasons:
- Team expertise in Kotlin
- Type safety for complex DOM manipulation
- JetBrains sponsorship might have encouraged JVM languages

## Lessons for ICHack 2026

1. **Uncommon languages work**: Kotlin backend is distinctive
2. **Browser extensions are viable**: Good platform for accessibility
3. **Measurable impact**: Lighthouse scores prove value
4. **API rate limiting**: Plan for throttling during demos
5. **Security matters**: Browser extensions face scrutiny

## Technical Challenges

| Challenge | Impact |
|-----------|--------|
| API rate limiting | Slow description generation during high load |
| Browser security | Extension permissions and CSP restrictions |
| DOM complexity | Different websites have different structures |
