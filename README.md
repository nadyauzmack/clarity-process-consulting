# The Relationship Perspective — development preview
Static Cloudflare Pages site, relationship and personal development coaching for adults. Working branch: clarity-life-strategy-rebuild. Do not merge into main or enable indexing until approval and launch checks are complete. Preview noindex is not access control; do not upload private client information.

## Global design rules
- Continuous seamless watercolor background that grows with page length; preserve lavender and misty blue palette and responsive layouts.
- No decorative numeric labels (01, 02, etc.) on cards, process steps, headings or sections; no CSS counters or scripts for decorative numbering. Meaningful prices, dates, durations and policy references are fine.
- Public coach name: Hope. Individual coaching only. Eight relationship service clusters. See docs/relationship-seo-research.md.

## Client journey
All page bodies populated, including resources hub and eight starter articles. Booking package selector honors pricing links via query parameter. It does not collect personal details, transmit form data or process payments. Configure verified HTTPS booking URLs and business email in assets/client-config.js only after vendor setup; update preview notices, policy details and booking copy before activation. No API keys in client files. Provider checkout must independently enforce package prices and agreement; URL parameters are not payment authority.

## Proposed business defaults for approval
- $130/60 minutes; 4 sessions $468, 8 sessions $832, 24 sessions $2,184. Weekly 4- and suggested 8-session cadence; 4 per month for 6 months. Upfront package payment, no auto-renewal; installments not configured.
- 24-hour notice, reasonable emergency discretion, pro-rata refunds at paid rate for unused sessions; proposed completion windows 6 weeks, 12 weeks, 7 months from first session, with extensions/refunds instead of automatic forfeiture.
- Adults only, no clinical, couples, legal or emergency services; no recording without explicit agreement. Proposed policy pages require final review and verified business details.

## Launch checklist
- Verify business/legal name, domain, trademark, address/contact and authorization to publish testimonials (including attribution and disclosure where applicable).
- Choose secure scheduler/payment/video provider, timezone, available hours, package redemption and confirmation flow; test payment/refund/booking in sandbox; do not collect sensitive intake on static pages.
- Confirm policy terms, privacy data inventory, retention, vendors, consumer rights and jurisdiction with qualified counsel; publish final effective dates and agreement at checkout.
- Verify production URL, canonical URLs, sitemap, metadata/social sharing, indexing, analytics with privacy review, accessibility (WCAG 2.2 AA target, not certified), mobile/desktop and keyboard testing, links, performance, contrast and appointment flow.
- Keep existing production site unchanged until explicit approval.
