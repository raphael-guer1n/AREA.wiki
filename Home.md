<div align="center">
<h1>AREA Project</h1>
</div>

## Why this project?
- Automation platform inspired by IFTTT/Zapier: an Action automatically triggers a REAction on another service.
- Target: a REST API in Go served to a Next.js web interface and a Flutter mobile app.
- For the complete context and license, see `README.md` in the root directory.

## What you'll find here
- Product vision and target architecture.
- Summary of technical choices and links to POCs.
- Practical resources for contributing: code of conduct, license, directory structure.

## Selected stack (overview)
- Backend: Go for business logic and AREA orchestration.
- Web: Next.js for a fast, SEO-friendly, and easy-to-deploy UI.
- Mobile: Flutter for a consistent cross-platform experience.
- Data: PostgreSQL for the primary relational schema (JSONB if needed).
- Full details and justification: see Technology Choices page.

## Quick Repository Organization
- `README.md`: General project overview and objectives.
- `POC/Backend`, `POC/Web`, `POC/Mobile`, `POC/DB`: Comparison notes and minimal examples from the POCs.
- `CODE_OF_CONDUCT.md` and `LICENSE`: Governance and legal framework.