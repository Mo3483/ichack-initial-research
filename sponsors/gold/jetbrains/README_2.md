# JetBrains - Additional Research (Jan 2025)

## The Big Story: Fleet is Dead, Agentic AI is the Future

**Fleet IDE (RIP Dec 2025)**:
- Started in 2019 as lightweight, cloud-capable alternative to IntelliJ
- Repositioned multiple times (multi-language editor -> AI-first editor)
- JetBrains concluded: "another AI editor would not stand out, especially in a market filled with AI-first VS Code forks"
- Final verdict: rebuilding IntelliJ capabilities inside Fleet "did not create enough value"

**What's replacing it - Junie**:
- Autonomous AI coding agent (not assistant - it *acts*)
- Can explore projects, write code, run tests, share results
- Three modes: Brave (autonomous), Think (thorough analysis), Auto (collaborative)
- 30% faster after recent updates
- MCP support (connects to databases, file systems, APIs)
- 83% of managers say it increases productivity (JetBrains survey, June 2025)
- Eventually merging into the main AI chat

**JetBrains Air**: A new agentic development environment built on Fleet's platform, shipping as a separate product.

## Space Also Dead

JetBrains' all-in-one collaboration platform (Space) was discontinued:
- Stopped selling May 2024
- Fully discontinued June 1, 2025
- SpaceCode (the replacement) was ALSO cancelled (Nov 2024)
- Reason: weak adoption - customers wanted integrations with Slack, other CI/CD tools, which undermined the all-in-one concept

Customer reaction was rough: "I am deeply disappointed... Space has been integral to our workflow."

## Russia Exit (Context)

After the Ukraine invasion (March 2022):
- Suspended all R&D in Russia, closed Moscow/Novosibirsk/St. Petersburg offices
- Relocated 800+ employees with families (and pets) to Amsterdam, Munich, Berlin, Cyprus, Serbia, Armenia
- 250 employees moved via Jobbatical in weeks
- Those who couldn't relocate had to leave
- Described as "the most difficult decision JetBrains has ever made"

This is significant context - JetBrains was founded by Russians and had most developers in Russia. They made a hard choice.

## AI Strategy: JetBrains AI vs Copilot

**JetBrains AI strengths**:
- Deep IDE integration (reads PSI index, understands module structure, inheritance, naming conventions)
- Better for large projects/monorepos
- Now includes OpenAI, Anthropic, Google models (GPT-5 support Aug 2025)
- Local model support coming (Ollama/LM Studio connectors)
- Code not used to train external models
- Bundled with All Products Pack from 2025.1

**When Copilot wins**:
- Teams 70%+ in VS Code with GitHub workflows
- Universal availability, quick setup

## HN/Community Criticism

From a thread about Fleet dropping KMP support:
- Frustration with "VSCode-like simplified UI" - removing power user features
- Longstanding bugs unfixed for years
- Performance still "sluggish" compared to VSCode
- BUT: even critics acknowledge superior refactoring and merge conflict resolution

Internal quote: Fleet "is no longer seen as a good direction."

## Interesting Questions to Ask

1. **On Fleet's death**: "Fleet was positioned multiple times - multilanguage editor, AI editor, KMP IDE - what did you learn from that journey that's shaping Junie and Air?"

2. **On Junie's autonomous mode**: "Junie's 'Brave Mode' lets it operate without user confirmation - how do you build trust that it won't break things? What guardrails exist?"

3. **On the Russia exit**: "JetBrains relocated 800+ people from Russia in 2022 - how did that affect the company culture and engineering organization?"

4. **On Space's failure**: "Space was discontinued because customers wanted integrations instead of all-in-one - does that change how you think about building developer tools? Is the 'everything JetBrains' vision still viable?"

5. **On AI competition**: "With everyone building AI coding assistants, what's JetBrains' moat? Is it just IDE integration, or something deeper?"

6. **On the new UI criticism**: "There's been community pushback on the new UI removing power user features for a simpler VSCode-like experience - how do you balance accessibility vs power?"

---
Sources: [Fleet Future Announcement](https://blog.jetbrains.com/fleet/2025/12/the-future-of-fleet/), [Junie](https://www.jetbrains.com/junie/), [Space Discontinuation](https://blog.jetbrains.com/space/2024/05/27/the-future-of-space/), [JetBrains Ukraine Statement](https://blog.jetbrains.com/blog/2022/03/11/jetbrains-statement-on-ukraine/), [Jobbatical Case Study](https://www.jobbatical.com/case-study/jetbrains), [HN Thread on Fleet/KMP](https://news.ycombinator.com/item?id=43015387), [JetBrains AI vs Copilot](https://techpoint.africa/guide/jetbrains-ai-vs-github-copilot/)
