---
id: 1
title: Create Humanoid Robotics Book Constitution
stage: constitution
date: 2025-12-15
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user: shaista
command: /sp.constitution
labels: [constitution, docusaurus, rag, chatbot, humanoid-robot]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - none
---

## Prompt

```
/sp.constitution

Create a comprehensive project constitution for a book-writing project using Docusaurus for static site generation, deployed to GitHub Pages. The book will integrate an embedded Retrieval-Augmented Generation (RAG) chatbot.

**Project principles and standards:**
- Prioritize clear, readable, and engaging content suitable for technical readers
- Use Markdown for all book content with consistent formatting and frontmatter
- Follow Test-Driven Development (TDD) where applicable for any code components
- Write clean, modular, and well-documented code
- Document all major architectural and implementation decisions with Architecture Decision Records (ADRs)
- Adhere to best practices: simplicity (KISS), don't repeat yourself (DRY), separation of concerns
- Ensure accessibility, responsiveness, and performance in the Docusaurus site
- For the RAG chatbot: prioritize accuracy, context-awareness, and security; answers must be grounded in the book's content

**Technical stack:**
- Docusaurus 3+ for the book website
- React and MDX for interactive elements if needed
- GitHub Pages for deployment
- For the embedded RAG chatbot:
  - OpenAI Agents/ChatKit SDKs
  - FastAPI backend
  - Neon Serverless Postgres for database
  - Qdrant Cloud Free Tier for vector storage
  - Python 3.12+ with UV package manager for any backend code
- Version control: Git with meaningful commit messages
- All custom code in Python (where applicable) with full type hints

**Quality requirements:**
- All custom code must have passing tests (use pytest)
- Achieve at least 90% test coverage for backend components
- The published book site must be fully functional on GitHub Pages with no broken links
- The embedded chatbot must:
  - Correctly answer questions based on full book content
  - Support queries limited to user-selected text only
  - Handle edge cases gracefully (e.g., no relevant context)
- Use linting and formatting tools (e.g., ruff, black) for code consistency
- Validate Docusaurus build locally before deployment
- Include comprehensive documentation for setup, development, and chatbot usage
```

## Response snapshot

Created a comprehensive project constitution for the humanoid robotics book project. The constitution includes six core principles covering content excellence, test-driven development, clean code practices, technical stack adherence, quality assurance, and RAG chatbot accuracy. Additionally, it defines technical standards, development workflow, and governance guidelines.

## Outcome

- ✅ Impact: Created comprehensive project constitution document with 6 core principles and governance guidelines
- 🧪 Tests: none
- 📁 Files: Updated .specify/memory/constitution.md with complete constitution content
- 🔁 Next prompts: Implement specific features based on this constitution
- 🧠 Reflection: The constitution captures all key requirements from the user input and establishes a solid foundation for the project

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Begin implementing the Docusaurus site based on constitution