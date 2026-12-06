<h1 align="center">Hi, I'm James Miller</h1>
<p align="center">full-stack engineer · CS student, University of Queensland</p>

## Who Am I?
- full stack software engineer, with an interest in machine learning.
- When I'm not coding I can be found: scuba diving, painting warhammer models, reading or jogging.
  
## Projects
### Tutorlink - [Live Demo](https://tutorlink.dev) · [Frontend](https://github.com/jameswilmiller/TutorLinkFrontEnd) · [Backend](https://github.com/jameswilmiller/TutorLinkBackEnd)
A full-stack tutoring marketplace connecting students with tutors

**Stack:** React · Spring Boot · PostgreSQL · AWS

**Built:**
- JWT auth with refresh-token rotation and a token-revocation flow
- Paginated, database-backed tutor search with indexed lookups
- Global exception handling for consistent, safe API error responses
- Rate limiting, file-upload validation, and async email delivery
- Structured logging and a Spring Actuator health endpoint for observability
- JUnit test suites across the service layer

### Bash Royale - [repo](https://github.com/bilooty/bash-royale)
Led a team of five to win the Best Game prize at UQCS-2026 Hackathon, building a multiplayer real-time lane-battler that renders in the terminal in under 48 hours.

**Stack:** C# 

**Built:**
- Deterministic lockstep simulation on a fixed tick, integer-only maths, no authoritative server
- Targeting with aggro/attack ranges, air-ground layer rules, and stable tie-breaking
- A* pathfinding over rectangular unit footprints rather than point positions
- Unit and spell behaviours composed from reusable behaviour types
- Buffered terminal renderer with non-blocking input polling
- Engine-free simulation core, runnable headless in tests

### Tradewire *(work in progress)*
A low-latency trading system I'm building in C++ to learn systems programming. I'm starting with a parser for Nasdaq's ITCH 5.0 market data feed, which reads the raw binary messages the exchange sends out (orders added, cancelled, executed and so on) and decodes them into typed C++ objects.

**Stack:** C++20 · CMake



  
## Open Source  
- [microsoft/vscode-pull-request-github #8840](https://github.com/microsoft/vscode-pull-request-github/pull/8840) — added a feature to easily compare commit SHAs in the commit tree, (first open source contribution!)
