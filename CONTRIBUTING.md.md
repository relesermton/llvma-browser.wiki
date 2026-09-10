# LLVMA Contribution Guidelines

Welcome to LLVMA! We are building an open, privacy-preserving hybrid search engine powered by integrated AI. These guidelines will help you understand our development process, standards, and how to get your contributions reviewed and merged smoothly.

---

## 🧭 Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [What We Welcome](#what-we-welcome)
3. [Development Workflow](#development-workflow)
4. [Commit Conventions](#commit-conventions)
5. [Code Style & Quality Standards](#code-style--quality-standards)
6. [Testing Guidelines](#testing-guidelines)
7. [Submitting a Pull Request](#submitting-a-pull-request)
8. [Issue Triage & Reporting](#issue-triage--reporting)

---

## 1. Code of Conduct

We are committed to providing a friendly, safe, and welcoming environment. All contributors and maintainers are expected to:
- Be respectful and collaborative.
- Provide constructive feedback.
- Focus on what is best for the community and users.

---

## 2. What We Welcome

You do not need to be a search engine or AI expert to contribute. We appreciate:
- **Core Search Engine**: Enhancements to BM25 sparse indexing, vector storage, and reranker algorithms.
- **Connectors**: New web, database, or document crawlers (PDF, Notion, Markdown, etc.).
- **LLM Integrations**: Adding support for new local or remote model providers.
- **Frontend / UX**: Interface cleanups, accessibility improvements, and response streaming animations.
- **Documentation**: Fixing typos, clarifying setup steps, adding diagrams, or writing guides.
- **Bug Fixes**: Identifying and resolving edge cases, memory leaks, or SSRF risks.

---

## 3. Development Workflow

### Step 1: Fork & Clone
```bash
git clone https://github.com/<your-username>/llvma.git
cd llvma
git remote add upstream https://github.com/llvma/llvma.git
Step 2: Create a Feature Branch
Always create a branch off the latest upstream/main:

git fetch upstream
git checkout -b feature/my-new-feature upstream/main
Step 3: Implement & Verify
Make your changes, ensure code adheres to style guidelines, and verify all tests pass.

Step 4: Rebase & Push
Keep your branch history clean by rebasing rather than merging:

git fetch upstream
git rebase upstream/main
git push origin feature/my-new-feature
4. Commit Conventions
We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification. Write concise, imperative commit titles:

feat: Adds a new user-facing feature or connector.
fix: Patches a bug or regression.
docs: Modifies documentation, comments, or wiki pages.
refactor: Code changes that neither fix bugs nor add features.
perf: Performance improvements (e.g., query latency optimizations).
test: Adds or fixes unit/integration tests.
chore: Build scripts, dependency updates, or tool configurations.
Example:

feat(reranker): support cross-encoder model caching
fix(crawler): prevent redirect loops on relative links
5. Code Style & Quality Standards
Python (Backend)
Formatter: black
Linter: ruff
Type Hints: Fully typed code checked via mypy.
cd backend
ruff check .
black --check .
mypy app/
TypeScript / React (Frontend)
Linter & Formatter: ESLint + Prettier
Type Checking: Strict TypeScript definitions.
cd frontend
npm run lint
npm run format:check
npm run typecheck
6. Testing Guidelines
Any PR that adds or alters logic must include tests:

Unit Tests: Test isolated modules (parsers, chunkers, tokenizers).
Integration Tests: Test end-to-end flow (indexing a mock document, executing a search query).
Run the test suite locally:

# Backend tests
pytest tests/ -v

# Frontend tests
npm run test
7. Submitting a Pull Request (PR)
Before clicking Create Pull Request, make sure:

[ ] Your code is up-to-date with upstream/main.
[ ] All linters, formatters, and automated tests pass.
[ ] Relevant documentation or configuration variables are updated.
[ ] Your PR description explains what changed and why.
[ ] You referenced related issues (e.g., Closes #42).
8. Issue Triage & Reporting
Reporting a Bug
Search existing issues first to avoid duplicates.
Include reproduction steps, your operating system, Docker/Python/Node versions, and error stack traces.
Requesting a Feature
Clearly describe the problem you want solved or the integration you want added.
Provide examples of how the new setting, connector, or API endpoint would work.
💬 Getting Help
If you run into issues during development or have questions about system architecture, feel free to open a thread under GitHub Discussions.