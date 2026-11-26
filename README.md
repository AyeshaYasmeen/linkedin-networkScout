# NetworkScout AI – Claude Skill

**Your AI-powered professional networking researcher.**

NetworkScout AI helps you discover relevant, genuinely active professionals to connect with on LinkedIn. It researches potential connections, verifies their public professional activity, explains why they may be worth connecting with, and drafts personalized LinkedIn invitation notes.

**The AI researches. You decide. You send every invitation.**

## What's included

Download `networkscout-skill.zip` to install NetworkScout AI as a custom Skill in Claude.

The package includes:

- `SKILL.md` – Main agent instructions and workflow.
- `references/agent-overview.md` – Agent purpose and operating principles.
- `references/onboarding.md` – User onboarding process.
- `references/research-methodology.md` – Public web research approach.
- `references/activity-verification.md` – Professional activity verification.
- `references/recommendation-selection.md` – Candidate selection criteria.
- `references/bias-prevention.md` – Recommendation diversity safeguards.
- `references/duplicate-prevention.md` – Duplicate recommendation checks.
- `references/message-generation.md` – Personalized invitation drafting.
- `references/approval-workflow.md` – User approval process.
- `references/privacy-and-safety.md` – Privacy and usage restrictions.

## Installation

1. Download `networkscout-skill.zip` from this repository.
2. Open [Claude](https://claude.ai/).
3. Navigate to **Customize → Skills**.
4. Choose the option to create or upload a Skill.
5. Upload `networkscout-skill.zip`.
6. Enable NetworkScout AI.

## How to use

Once installed and enabled, start a Claude conversation and say:

> Help me grow my professional network.

NetworkScout AI will guide you through onboarding, asking about your professional background, interests and networking goals.

You can optionally upload your LinkedIn data export to help personalize recommendations and avoid suggesting people you are already connected with.

Once onboarding is complete, ask it to research potential connections.

## What NetworkScout AI does

1. Understands your professional background and networking goals.
2. Discovers relevant professionals using public web search.
3. Checks publicly available evidence of recent professional activity.
4. Selects up to five suitable candidates.
5. Explains why each candidate may be relevant.
6. Drafts personalized LinkedIn invitation notes.
7. Presents recommendations for your approval inside Claude.

It aims to recommend five candidates when sufficient evidence is available. If fewer suitable candidates can be verified, it explains the shortfall.

## Important usage rules

NetworkScout AI follows a human-controlled networking approach.

- No LinkedIn APIs.
- No LinkedIn scraping or crawling.
- No automated LinkedIn browsing or profile extraction.
- No LinkedIn passwords or session cookies.
- No automated invitations or messages.
- No invented professional activity or shared connections.
- No numerical candidate scores.

**You remain in control.** NetworkScout AI never sends invitations. You review the recommendations, decide whom to contact, and send invitations yourself.

## Research limitations

Recommendations rely on publicly accessible information and the research capabilities available in your Claude account.

Not every professional's activity is publicly discoverable. NetworkScout AI will disclose when evidence is limited or unavailable rather than making unsupported claims.

An uploaded LinkedIn data export is optional and may not contain a complete history of your activity or connections.

## Scheduling

Scheduled research depends on the capabilities and plan available in your Claude account. Manual research is the primary workflow.

## Open source

NetworkScout AI is an open-source project. You are welcome to explore, use, and contribute to the project according to the repository's license.

**Research autonomously. Recommend intelligently. Connect manually.**
