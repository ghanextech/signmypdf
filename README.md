# SignMyPDF

> Add a signature to a PDF without printing, signing, and scanning.

**An open-source utility by [Ghanex Tech](https://github.com/ghanextech).** Built in the open so developers, students, designers, and users can contribute.

![Project status](https://img.shields.io/badge/status-project%20scaffold-blue) ![License](https://img.shields.io/badge/license-Apache--2.0-green) ![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen)

## What is SignMyPDF?

A privacy-conscious, browser-first tool for adding a drawn, typed, or uploaded signature to PDF documents.

This repository starts with the product definition, technical direction, and contributor documentation. **It is a project scaffold, not a finished application.** Features below are planned until code, tests, and release notes demonstrate otherwise.

## The problem we want to solve

People often need to sign a PDF but do not have a printer, scanner, or paid PDF editor available. Sending sensitive documents to an unknown third-party service can create additional privacy concerns.

## The idea

Make signing a PDF a short, understandable workflow: open a document, create or upload a signature, place it on the page, preview the result, and export a signed copy.

## Who can use it?

- Students and job applicants
- Freelancers and small businesses
- People completing everyday forms

## Planned MVP

The first useful version should focus on these user-visible capabilities:

- [ ] Open a PDF and preview its pages.
- [ ] Draw, type, or upload a signature.
- [ ] Move, resize, and position the signature on a selected page.
- [ ] Preview the final result before exporting.
- [ ] Process files locally in the browser where practical.

## Proposed technology stack

The stack is a starting proposal. Contributors may suggest alternatives through an issue before a large dependency or architecture change.

| Technology | Purpose |
|---|---|
| TypeScript + React + Vite | accessible browser interface |
| pdf-lib | embed signature artwork and export PDFs |
| Canvas API | draw and crop signatures |
| Vitest + Playwright | unit and browser tests |

## Suggested repository structure

```text
signmypdf/
├── docs/                 # Product, architecture, roadmap, and development docs
├── tests/                # Automated tests and safe fixtures
├── .github/              # Issue and pull request templates
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── SUPPORT.md
├── PRIVACY.md
└── LICENSE
```

The application source folders will be added with the first implementation PR; see [Development setup](docs/DEVELOPMENT.md).

## Getting started

1. Read [the project brief](docs/PROJECT_BRIEF.md) to understand scope and acceptance criteria.
2. Read [CONTRIBUTING.md](CONTRIBUTING.md) before making changes.
3. Check open issues and choose an issue labelled `good first issue` or `help wanted`.
4. Follow [Development setup](docs/DEVELOPMENT.md). The scaffold does not yet contain a runnable application, so implementation PRs should add the relevant package manifests and tests.

## How can anyone contribute?

You do not need to be an employee of Ghanex Tech. Contributions are welcome from beginners and experienced contributors, including:

- **Developers:** implement features, fix bugs, improve performance, write tests, and review code.
- **Designers:** improve usability, responsive layouts, accessibility, and icons.
- **Technical writers:** improve setup guides, examples, troubleshooting, and translations.
- **Testers and users:** report reproducible issues, test edge cases, and suggest useful workflows.
- **Domain contributors:** review requirements, file-format behaviour, privacy, and accessibility.

Start with an issue or discussion for larger changes. Small documentation corrections can usually be submitted directly as a pull request.

## Roadmap

- [ ] **Milestone 1:** PDF import, page preview, and visible signature placement
- [ ] **Milestone 2:** Signature positioning and output verification
- [ ] **Milestone 3:** Accessibility, keyboard support, and large-file handling

Track detailed tasks in [docs/ROADMAP.md](docs/ROADMAP.md). Roadmap items are proposals, not delivery promises.

## Privacy and safety

Keep document bytes in the browser by default. Do not upload documents or store signatures. Explain that placing a visible signature image is not the same as a cryptographic digital signature or a legally qualified electronic signature.

Read [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md) before submitting data-handling or security-sensitive changes.

## Project documentation

- [Project brief and requirements](docs/PROJECT_BRIEF.md)
- [Architecture proposal](docs/ARCHITECTURE.md)
- [Development setup](docs/DEVELOPMENT.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributing guide](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [Privacy notes](PRIVACY.md)
- [Support](SUPPORT.md)

## License

Licensed under the [Apache License 2.0](LICENSE). Contributions are submitted under the same license unless a separate written agreement says otherwise.

## Repository topics

`pdf, digital-signature, document-tools, privacy, open-source`

---

Maintained in the open by [Ghanex Tech](https://github.com/ghanextech). Suggestions and contributions are welcome.
