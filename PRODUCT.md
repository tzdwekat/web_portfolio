# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Primary: recruiters and engineering leaders hiring forward deployed or solutions engineers. They skim for a minute, often between other candidates, and need to decide whether to open the resume or write to Tariq.
Secondary: people who arrive from the @tariqthinks videos.

## Product Purpose
Tariq Dwekat's personal portfolio. Success is a visitor reading the work, opening the resume PDF, or sending an email.

## Positioning
Works on both sides of an enterprise deployment: in the room with the client from presales discovery to on-site rollout, and in the codebase merging core platform PRs so one client's solution becomes reusable for the next. Background in data engineering, observability and reliability.

## Capabilities and Constraints
- Static `index.html` in the repository root, plain HTML/CSS/JS with no build step.
- The resume lives at `assets/tariq-resume.pdf`; keep that path so existing links work.
- Latest three videos load from the YouTube Data API. The section must still work when that call fails.
- No browser-based resume uploader. It was removed deliberately; update the PDF through git.
- The phone number appears only in the resume PDF, never on the page.

## Brand Commitments
Name: Tariq Dwekat. Video channel name: tariqthinks. No binding visual identity.

## Evidence on Hand
- `assets/tariq-resume.pdf` (2026) is the source of truth for roles, dates, metrics, skills and certifications.
- `assets/profile-pic-1.jpg`: portrait.
- No client names, testimonials, logos or project screenshots are available. Clients are described only by industry. Do not invent any.

## Product Principles
- Every number on the page traces to the resume.
- Say what was built and for whom before saying what it was built with.
- Engineering work leads; video work is present but secondary.
- The resume and email are never more than one action away.
