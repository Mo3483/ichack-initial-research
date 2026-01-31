# WebSynth.ai

**Track:** Anthropic - Build with Claude
**Prize:** Winner (Nintendo Switch)
**Devpost:** https://devpost.com/software/websynth-ai
**GitHub:** https://github.com/suhas-arun/websynth

## Project Overview

WebSynth.ai is a Claude-enhanced front-end programming tool designed to streamline web development. The platform combines agentic AI workflows with an interactive drag-and-drop interface to transform creative ideas into functional code.

## What It Does

The tool enables users to describe front-end elements through a customizable interface, which then leverages Claude via a **multi-agent workflow**. The system features three specialized agents:

1. **Project Manager** - Coordinates tasks and workflow
2. **Programmer** - Generates code from descriptions
3. **Tester** - Validates and ensures code quality

Users can click-and-drag regions on screen to produce TypeScript elements by describing functionality in plain English.

## Why It Succeeded

1. **Multi-Agent Architecture**: Sophisticated use of Claude through coordinated autonomous agents that evaluate each other - exactly what Anthropic wants to showcase
2. **Practical Use Case**: Addresses real pain point of translating design concepts to code
3. **InterSystems IRIS Integration**: Leveraged sponsor technology (VectorSearch) to reduce hallucination
4. **Scalable Infrastructure**: Built with Docker and web containers showing production readiness
5. **Natural Interface**: Free-flowing design approach mimics actual designer workflows
6. **Team Size & Expertise**: 6-person team with strong technical depth

## Why This Won Over HM

- Multi-agent workflow showed deeper Claude integration than single-agent approaches
- Used additional sponsor tech (InterSystems IRIS) showing broader hackathon engagement
- Production-ready infrastructure with Docker/containers
- More sophisticated prompt engineering with agent evaluation loops

## Team Members

- Matt Gummow
- Suhas Arun
- Sidhanth Sureshkumar
- Viyan Raj
- Alex Timms
- Ben James

## Challenges Overcome

- LLM response unpredictability - implemented smart safeguards
- API cost optimization - balanced accuracy with budget
- WebSocket stability - robust reconnection logic
- Filesystem mirroring synchronization
- Tool-calling orchestration in agentic workflow
