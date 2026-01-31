# Summary

GoodNotes is the leading AI digital paper and note-taking app, founded in 2011 by Steven Chan and headquartered in London. With over 25 million monthly active users and 400+ employees across 40+ countries, GoodNotes has become the go-to handwriting and PDF markup tool for students and professionals. The app won Apple's 2022 iPad App of the Year and Google Play's Best of 2025. Key features include handwriting recognition, AI-powered math assistance, an AI assistant called "Ask Goodnotes," collaborative whiteboards, and cross-platform availability on iOS, iPadOS, macOS, Android, Windows, and web. Notably, GoodNotes is bootstrapped and self-funded, having never taken outside investment.

## Industry

EdTech / Productivity Software - specifically digital note-taking, PDF annotation, and AI-powered learning tools.

## Tech Stack

- **Primary Language:** Swift (with a large, modular codebase built over 10+ years)
- **UI Frameworks:** SwiftUI (for new features), UIKit (legacy), macOS via Catalyst
- **Concurrency:** Modern Swift Concurrency (migrating away from RxSwift)
- **Cross-Platform:** Swift compiled to WebAssembly (SwiftWasm), React for web UI, Progressive Web Apps (PWA), Trusted Web Activity for Android
- **Core Technologies:** Custom rendering engine, proprietary ink engine, local-first sync using CRDT + event sourcing
- **Build Tools:** Swift Package Manager (exclusively), mono-repo structure
- **CI/CD:** CircleCI, GitHub Pull Requests, Slack bot for build triggers
- **Testing:** Unit tests on all modules (run on every branch), UI tests (daily and pre-release), weekly QA/release cycle

## Interesting Question to Ask

"GoodNotes is one of the few apps that has successfully compiled Swift to WebAssembly to share core logic across platforms. What were the biggest technical challenges you faced in making your local-first CRDT sync engine work consistently across native iOS, web, and Android clients, and how did you handle edge cases where platform-specific behaviors diverged?"

## Values

1. **Winning Like a Sports Team** - Every team plays a crucial role; success relies on collaboration, trust, and open dialogue across functions
2. **Learning and Growing Fast** - Constantly feeding minds to grow personally, professionally, as a team, and as a company
3. **Taking Ownership** - Focus on getting work done rather than fixed schedules; accountability over micromanagement
4. **Dream Big** - Ambitious vision for the product's impact
5. **User-Centric Focus** - Understanding and addressing user needs is the foundation of everything they build

## Culture rumours

**From Glassdoor (4.9/5 stars, 100% would recommend):**
- Very friendly and supportive team with genuinely nice, approachable colleagues
- Healthy work-life balance with no pressure to overwork (company is bootstrapped, so no VC-driven crunch)
- Regular socials and team activities that build strong community
- Attractive salary package with stock options, device budget, home office upgrades, gym membership, and personal growth funding
- More than half the team is remote with flexible hours

**Potential Cons:**
- Company feels "top-led" which may not suit everyone
- Technical interviews are less structured than big tech (harder to prepare for)
- Interview process can be lengthy (3-4 weeks) with multiple rounds

**Interview Process:**
- Typically: Recruiter call -> Technical/role interview -> Take-home challenge or 50-min HackerRank test -> Final rounds
- Difficulty rated 3.1/5; 45% report positive experience
- Covers coding, system design, general engineering knowledge, and presentation skills
