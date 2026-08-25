# Wagon Charters Mobile Repository Guide

This file owns repository-specific constraints. Machine-wide policy remains applicable.

## Product and public-content contract

This is the mobile-first Wagon Charters booking/marketing surface and static build. Treat prices,
capacity, accessibility, alcohol, cancellation, tax, contact, booking, availability, imagery, and
legal-business claims as public operational facts. Change them only from owner-confirmed evidence;
do not infer them from old pages or drafts.

- `src/content.ts` is the implementation source for ride facts; keep visible copy, CTA state,
  constraints, and outbound booking links consistent.
- `notes/launch-checklist-draft.txt` is a dated handoff/checklist, not evergreen authority. Open
  boxes and legal/tax/ownership items remain unresolved until the owner confirms them.
- Keep unavailable rides disabled. Do not expose test products, test mode, placeholder contacts,
  generated vehicle imagery as real inventory, or unapproved booking links.
- Do not enter Squarespace, payments, analytics, Search Console, domain, customer, or booking data
  into Git. Live commerce/account changes and customer communications require explicit authority.

## Verification

Use the pinned lockfile:

```bash
npm ci
npm run typecheck
npm run build
```

Visual/content changes require rendered phone and desktop review, keyboard/focus checks, outbound
link validation, and comparison of the built `docs/` mirror with the exact source candidate. Do not
claim Squarespace checkout, payment, email, domain, analytics, or live booking readiness from this
static build alone.

## Publishing and completion

The canonical remote is `derek-betz/wagon-charters-mobile`. Preserve local-only commits and
unrelated work until ownership and delivery are reconciled. Do not push, deploy, publish static
output, edit Squarespace, transact payments, or rewrite history without explicit authority.
Completion requires a reviewed diff, deterministic build, real responsive inspection, fact/link
review, and a precise local-only, proposed/PR, published, or blocked state.
