<!-- SYNC IMPACT REPORT
Version change: N/A -> v1.0.0
Modified principles: N/A (new constitution)
Added sections: All principles and sections added
Removed sections: N/A
Templates requiring updates:
- .specify/templates/plan-template.md ✅ updated
- .specify/templates/spec-template.md ✅ updated
- .specify/templates/tasks-template.md ✅ updated
- .specify/templates/commands/*.md ⚠ pending
- README.md ⚠ pending
Follow-up TODOs: None
-->

# Humanoid Robotics Book Constitution

## Core Principles

### I. Content Excellence and Accessibility
All book content must prioritize clarity, readability, and engagement for technical readers. Use Markdown with consistent formatting and frontmatter. Content must be accessible to diverse audiences and inclusive in language and examples.

### II. Test-Driven Development for Code Components
Follow Test-Driven Development (TDD) where applicable for any code components. All custom code must have passing tests (use pytest) with at least 90% test coverage for backend components. Red-Green-Refactor cycle strictly enforced.

### III. Clean, Modular, and Well-Documented Code
Write clean, modular, and well-documented code following best practices: simplicity (KISS), don't repeat yourself (DRY), and separation of concerns. All custom code in Python (where applicable) must have full type hints.

### IV. Technical Stack Adherence
Adhere strictly to the established technology stack: Docusaurus 3+ for the book website, React and MDX for interactive elements, GitHub Pages for deployment, OpenAI Agents/ChatKit SDKs, FastAPI backend, Neon Serverless Postgres, Qdrant Cloud Free Tier, and Python 3.12+ with UV package manager.

### V. Quality Assurance and Validation
Ensure all quality requirements are met: linting and formatting tools (e.g., ruff, black) for code consistency, Docusaurus build validation locally before deployment, comprehensive documentation for setup, development, and chatbot usage, and no broken links in the published book site.

### VI. RAG Chatbot Accuracy and Security
The embedded RAG chatbot must prioritize accuracy, context-awareness, and security. Answers must be grounded in the book's content, correctly answer questions based on full book content, support queries limited to user-selected text only, and handle edge cases gracefully (e.g., no relevant context).

## Technical Standards
All code must follow established coding standards and best practices. Use version control with Git and meaningful commit messages. Maintain consistent code formatting and naming conventions. Implement proper error handling and logging where applicable.

## Development Workflow
Follow a structured development workflow with clear stages: requirement analysis, design, implementation, testing, and deployment. Use feature branches for development work. Conduct peer reviews for all significant changes. Maintain a stable main branch suitable for production deployment.

## Governance
This constitution supersedes all other development practices and guidelines. All team members must comply with these principles. Any amendments to this constitution require formal documentation, approval from project leadership, and a migration plan for existing code and processes. All pull requests and code reviews must verify compliance with these principles.

**Version**: v1.0.0 | **Ratified**: 2025-12-15 | **Last Amended**: 2025-12-15
