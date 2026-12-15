---
title: "GitHub Sponsors is still not paying thousands of dollars"
description: "Discover why GitHub Sponsors is still not paying thousands of dollars to open source developers due to unresolved account payout bugs and support delays."
category: "News"
publishedAt: "2026-12-15T10:25:41.124Z"
updatedAt: "2026-12-15T10:25:41.124Z"
keywords: ["GitHub Sponsors is still not paying thousands of dollars to open source devs","GitHub Sponsors payout bug","open source funding issues","GitHub support delay","Stripe Connect payout terms"]
tags: ["GitHub","Open Source","Dev Community","Funding"]
faqs: [{"q":"Why are my GitHub Sponsors payouts delayed beyond sixty days?","a":"Your account may be caught in a persistent bug that silently switches your profile to manual payout mode pending an unnotified review, requiring direct support intervention to resolve."},{"q":"How can I check if my account is affected by the manual payout bug?","a":"Check your GitHub Sponsors dashboard and your connected Stripe account settings to see if your payout status requires manual release from GitHub rather than processing automatically."},{"q":"What should I do if my GitHub support ticket for missing funds is ignored?","a":"Keep your ticket reference numbers documented, verify your dashboard metrics, and consider participating in active community discussion threads where maintainers aggregate unresolved payout reports."},{"q":"Does GitHub Sponsors charge incorrect fees on donations?","a":"Yes, isolated high-profile bugs have occurred where incorrect fees were deducted from individual donations, though these typically require public exposure to receive expedited fixes."}]
lane: "trending"
---

If you depend on community funding for your packages and tools, recent community reports reveal that GitHub Sponsors is still not paying thousands of dollars to open source devs due to a persistent manual review bug. Many developers across different regions have found their accounts unexpectedly locked into manual payout states without notice, resulting in months of delayed or withheld funds. This situation raises serious operational concerns for maintainers who rely on predictable revenue to sustain their daily work on libraries and utilities.

## The Anatomy of the GitHub Sponsors Payout Bug

The root of the problem stems from automated compliance and account review flags that silently transition profiles into a manual payout mode. According to publicly tracked discussions and support tickets dating from 2025 through late 2026, developers who receive initial sponsorships from corporate entities or individuals often experience indefinite holds. Under GitHub's standard Terms of Service, funds are supposed to be remitted sixty days after the first sponsorship is initiated. However, numerous maintainers have waited well beyond this window, sometimes surpassing one hundred and thirty days without receiving their money.

This behavior also potentially conflicts with underlying payment processor requirements. For instance, Stripe Connect terms specify that businesses must pay out funds within timelines ranging from ten days to two years depending on the country, but keeping funds indefinitely pending manual intervention creates compliance friction. When automated verification flags an account, the backend database often requires direct human intervention from support staff to flip the toggle back to automatic monthly payouts around the twenty-second of each month.

## Impact on Independent Developers and Maintainers

For solo developers and maintainers who treat open source as part of their livelihood, waiting months for funds creates severe cash flow predictability issues. Unlike enterprise software sales with net-thirty terms, open-source sponsorship is usually micro-funding meant to cover infrastructure costs, coffee, or minor living expenses. When payouts stall, maintainers are forced to spend valuable development time hunting down support tickets instead of writing code or shipping updates.

Consider a simple Node or Next.js dependency maintainer who relies on a steady stream of small monthly donations. If a bug traps their incoming funds in Stripe with a status requiring manual release from GitHub, the developer sees zero balance in their bank account despite visible pledges on their public profile. The financial strain is compounded when support requests sit unanswered for weeks or months, leaving creators in the dark.

## Tracking the Scale of Unpaid Funds

Public tracking data compiled from GitHub community discussions highlights a recurring pattern across multiple distinct ticket threads, including discussions #180328, #187512, and #208563. Across a small sample of affected maintainers tracked in late 2026, thousands of dollars in sponsorships remained either severely delayed or entirely unpaid until public pressure was applied. For example, developers from various global regions reported sums ranging from equivalent amounts in local currencies up to over two thousand dollars stuck in limbo.

What makes these cases particularly frustrating is the apparent inconsistency in how GitHub resolves them. While high-profile incidents—such as a recent bug where a one-thousand-dollar fee was mistakenly taken from a one-thousand-dollar donation—receive rapid attention after public outcry on platforms like Hacker News, everyday bug reports concerning routine payout withholdings often languish. Multiple maintainers reported reaching out directly to GitHub staff and executives on social channels without receiving a response, illustrating a significant gap in developer relations triage.

## What Affected Developers Can Do Right Now

If you suspect your open-source revenue stream is affected by this ongoing issue, proactive monitoring is essential. Do not simply assume that a delay is standard processing time if it exceeds the sixty-day threshold outlined in the platform documentation. Check your payout dashboard settings to verify whether your account status is incorrectly marked as manual rather than automatic.

```json
{
  "payout_status": "manual_review_pending",
  "expected_remittance_days": 60,
  "actual_delay_days": 131
}
```

If your funds are stuck, open a support ticket immediately, reference related community discussion numbers if your symptoms match, and keep detailed records of your Stripe dashboard states. While individual outreach to support can be slow, documenting ticket reference numbers provides a paper trail if public escalation becomes necessary. For a broader look at platform fee mechanics and funding anomalies, you can review related insights on the [GitHub Sponsors fee bug open source](/blog/github-sponsors-fee-bug-open-source) discussion.

## Key takeaways

- GitHub Sponsors accounts can be silently trapped in manual payout mode due to an unresolved platform bug.
- Payout delays frequently exceed the stated sixty-day Terms of Service window, sometimes stretching past four months.
- Affected developers often report that standard support tickets go unanswered unless the issue gains public visibility.
- Maintaining detailed logs of your Stripe and GitHub dashboard states is crucial for tracking missing funds.

*Source and further reading: [GitHub Sponsors is still not paying thousands of dollars to open source devs](https://tadhglewis.dev/github-sponsors-not-paid/).*
