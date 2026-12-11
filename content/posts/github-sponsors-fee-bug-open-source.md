---
title: "GitHub Sponsors took a $1k fee on a $1k donation bug"
description: "Discover how a major payout bug where GitHub Sponsors took a $1k fee on a $1k donation affected open-source creators and what you must check."
category: "News"
publishedAt: "2026-12-11T06:17:21.859Z"
updatedAt: "2026-12-11T06:17:21.859Z"
keywords: ["GitHub Sponsors took a $1k fee on a $1k donation","GitHub Sponsors bug","open source donations","GitHub payment processing fee","one time sponsorships bug"]
tags: ["GitHub","Open Source","Development","Tools"]
faqs: [{"q":"What caused the GitHub Sponsors one-time donation fee bug?","a":"The bug inverted the calculation for one-time contributions on organization accounts, treating the 6% processing fee value as the actual payout and keeping the rest."},{"q":"How can I check if my open-source project was affected?","a":"You must export your transaction history as a CSV from your dashboard and manually compare the listed payout amounts against your activity feed for any one-time sponsorships."},{"q":"What payment method should maintainers recommend to donors right now?","a":"Maintainers should ask supporters to use monthly recurring sponsorships instead of one-time options until the platform fully resolves and patches the bug."},{"q":"Are personal accounts affected by the same fee inversion?","a":"Personal accounts with a 0% fee structure resulted in zero-dollar payouts for one-time donations, meaning those funds failed to reach the developer entirely."}]
lane: "trending"
---

When building open-source projects alongside our daily work in Flutter and Next.js, managing funding and sustainability often takes a backseat to writing code. However, a startling discovery shared by the creator of OpenFreeMap revealed that GitHub Sponsors took a $1k fee on a $1k donation due to a critical logic bug affecting one-time sponsorships. If you rely on funding platforms to support your independent utility libraries, backend services, or frontend packages, understanding how this accounting error occurred is vital for protecting your revenue. 

## Understanding the OpenFreeMap Sponsoring Incident

OpenFreeMap grew rapidly after launching, reaching 219 million monthly unique visitors and serving two petabytes of data each month. About five months after launch, donations successfully covered the hosting and generation servers, becoming entirely self-sustaining later thanks to free bandwidth and planet downloads provided by Cloudflare. Hetzner also supported this infrastructure by only raising prices on existing auction servers by three percent, avoiding the massive spikes seen as RAM prices exploded.

Despite these efficient operations and growing sponsorships reaching roughly 1,100 EUR per month, a deeper financial audit revealed severe discrepancies. The project relied exclusively on GitHub Sponsors as its single donation platform. While monthly recurring sponsorships functioned normally, one-time sponsorships failed to pay out correctly. Instead of transferring the funds to the developer, the platform silently mishandled the accounting.

## How the Processing Fee Bug Altered Transactions

For organization accounts, the standard processing fee for GitHub Sponsors is six percent. When examining the transaction export CSV, the numbers exposed a severe inversion of math. For instance, a transaction date of December 7, 2026, showed a one-time donation of $1,000 with a processed amount of $60.00 marked as settled. Another entry from December 1, 2025, showed a $50 one-time donation resulting in a $3.00 payout.

```json
{
  "tier_name": "$1,000 one time",
  "processed_amount": 60.00,
  "fee_percentage": 0.06,
  "status": "settled"
}
```

By multiplying the donation amount by the six percent organization fee, the platform accidentally treated the exact fee value as the payout while categorizing the remaining balance as the fee. Personal donations, which carry a zero percent fee, resulted in a payout of zero dollars entirely. In total, approximately $5,400 in one-time sponsorships collected for OpenFreeMap were kept by the platform under the label of fees.

## Verifying Impact Across Other Open Source Projects

This bug has been active since at least September 2024, meaning it persisted for over two years across thousands of dollars in creator donations. Given the scale of the platform, which has facilitated over $40 million in total funding, developers must investigate whether their own repositories are impacted. Because platform interfaces often lack clear transactional transparency, relying solely on dashboard notifications can mask underlying accounting failures.

For developers managing multiple packages, auditing financial records requires cross-referencing your Sponsors Activity Feed directly against your exported CSV transaction sheets. Since finding and contacting individual sponsors can be extremely difficult due to platform limitations, manual data validation remains the most reliable auditing strategy available.

```typescript
interface SponsorTransaction {
  date: string;
  tierName: string;
  processedAmount: number;
  status: string;
}

function auditTransaction(tx: SponsorTransaction): boolean {
  if (tx.tierName.includes("one time")) {
    return tx.processedAmount > 0;
  }
  return true;
}
```

## Actionable Steps for Independent Developers and Maintainers

If you maintain open-source packages and receive financial support through your repository infrastructure, consider taking immediate defensive measures. First, temporarily disable or discourage one-time sponsorships until platform providers officially resolve and patch these calculation errors. Encourage supporters to use monthly recurring sponsorships instead, keeping in mind that subscribers can cancel those recurring payments immediately after contributing if they prefer a single transaction.

Second, perform a complete audit of your past payment logs. Export your transaction histories and check if any high-tier contributions match the inverted fee pattern. If you notice discrepancies similar to those experienced by OpenFreeMap, open support tickets immediately and reach out to community contacts to escalate the issue.

## Key takeaways

- GitHub Sponsors suffered from a critical accounting bug where one-time donations were inverted with processing fees, resulting in massive underpayments.
- Organization accounts faced an inverted math error where a 6% fee calculation erroneously became the total payout amount for high-tier donations.
- Personal donations with a 0% fee structure resulted in $0 payouts, with funds entirely unaccounted for in standard transfer summaries.
- Maintainers should audit their transaction export CSV files immediately and temporarily steer supporters toward monthly recurring sponsorships instead of one-time tiers.

*Source and further reading: [GitHub Sponsors took a $1k fee on a $1k donation](https://hyperknot.com/blog/github-sponsors-fee-bug/).*
