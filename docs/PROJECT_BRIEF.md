# Project brief — SignMyPDF

## Name

SignMyPDF (`signmypdf`)

## One-line description

Add a signature to a PDF without printing, signing, and scanning.

## What is the project about?

A privacy-conscious, browser-first tool for adding a drawn, typed, or uploaded signature to PDF documents.

## User problem

People often need to sign a PDF but do not have a printer, scanner, or paid PDF editor available. Sending sensitive documents to an unknown third-party service can create additional privacy concerns.

## Proposed idea

Make signing a PDF a short, understandable workflow: open a document, create or upload a signature, place it on the page, preview the result, and export a signed copy.

## Target users

- Students and job applicants
- Freelancers and small businesses
- People completing everyday forms

## MVP scope

- [ ] Open a PDF and preview its pages.
- [ ] Draw, type, or upload a signature.
- [ ] Move, resize, and position the signature on a selected page.
- [ ] Preview the final result before exporting.
- [ ] Process files locally in the browser where practical.

## Out of scope for the first version

- User accounts, cloud sync, and paid plans unless a later issue demonstrates a real need.
- Unreviewed destructive actions or automatic submission of user data.
- Unsupported claims about accuracy, legal compliance, or guaranteed output quality.
- Mandatory third-party AI services where a useful local or manual workflow is possible.

## Proposed technology stack

| TypeScript + React + Vite | accessible browser interface |
| pdf-lib | embed signature artwork and export PDFs |
| Canvas API | draw and crop signatures |
| Vitest + Playwright | unit and browser tests |

## Acceptance criteria for the MVP

- A first-time user can understand the purpose and use the core workflow from the documentation.
- Input validation and failure states are clear.
- Output is verified before the application reports success.
- Automated tests cover the main transformation or workflow.
- Privacy-sensitive data is not collected or transmitted without explicit user action.
- Setup instructions are tested on at least one documented development environment.

## First contribution candidates

- **Build a signature drawing pad with undo and clear controls**
- **Add a PDF page thumbnail navigator**
- **Add tests for signature placement coordinates**

## Project status

Documentation and product definition scaffold. Implementation has not yet been completed. Maintainers should update this section as working features land.
