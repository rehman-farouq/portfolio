---
title: "PocketBase Has Moved Off GitHub: What Developers Need to Know"
description: "PocketBase has moved off GitHub to a self-hosted platform. Learn what this means for your workflow, security updates, and how to track new releases."
category: "News"
publishedAt: "2026-11-29T21:02:50.697Z"
updatedAt: "2026-11-29T21:02:50.697Z"
keywords: ["PocketBase has moved off GitHub","PocketBase GitHub migration","PocketBase new home","ganigeorgiev pocketbase","PocketBase updates"]
tags: ["PocketBase","Backend","GitHub","DevOps"]
faqs: [{"q":"Where is the new home of PocketBase?","a":"The project has moved to ganigeorgiev.com/pocketbase, with the source repository hosted at ganigeorgiev.com/pocketbase/pocketbase."},{"q":"Is there a GitHub mirror available?","a":"No, the author has stated there will be no GitHub mirror, or at least none maintained by them."},{"q":"How do I get security updates now?","a":"You must visit the new home at ganigeorgiev.com/pocketbase to resubscribe for new releases and security updates."},{"q":"When did the repository get archived?","a":"The repository was archived by the owner on October 26, 2026, and is now completely read-only."}]
lane: "trending"
---

If you use PocketBase for your applications, you need to know that PocketBase has moved off GitHub entirely. The project repository was archived on October 26, 2026, and is now strictly read-only. For developers building systems with Flutter and Next.js, understanding this shift ensures you do not miss vital security updates or new releases.

## The Official New Home for PocketBase

The entire project has relocated away from the Microsoft-owned platform. Development no longer happens on the familiar issue tracker or pull request system you might have relied on for years. Instead, the creator has established a new infrastructure for the codebase.

You must update your bookmarks and references. The repository is now hosted directly at ganigeorgiev.com/pocketbase. If you visit the old GitHub repository, you will see it was archived by the owner on October 26, 2026, and turned into a read-only archive. Keeping your workflows pointing to the legacy URL will leave you isolated from the active codebase.

## No GitHub Mirror and What It Means for CI/CD

One of the most critical aspects of this migration is the absence of a mirror. The creator explicitly noted that there will be no GitHub mirror, or at least none maintained by the project author. This affects how automated pipelines, deployment scripts, and dependency checks operate.

If your local scripts or Continuous Integration pipelines pull directly from a GitHub fork or mirror, you need to audit those URLs. Pointing your tooling to the official source ensures your environment fetches the authentic codebase rather than a stale third-party mirror that might introduce vulnerabilities.

### Verifying Your Automated Workflows

Take a moment to check your configuration files, shell scripts, and build environments. If you reference the old repository path, your fetch commands will eventually break or pull outdated code. Update your remote fetch URLs to point to the new domain structure.

```bash
git remote set-url origin https://ganigeorgiev.com/pocketbase/pocketbase.git
git pull origin main
```

Keeping your local remotes updated avoids silent failures when preparing local builds for production deployments.

## Resubscribing to Releases and Security Advisories

Because the project has left the platform, you lose your automated notifications tied to that ecosystem. If you were previously watching the repository for new releases, tags, or critical security updates, those alerts will no longer arrive in your inbox through the usual notification bell.

You have to manually resubscribe in the new place to ensure you remain informed about security patches. Missing a security update in a backend-as-a-service tool can expose your application data. Make sure you check the new platform regularly or set up alternative monitoring for the official release feeds.

## Adapting Your Flutter and Next.js Tooling

For developers integrating PocketBase with modern frontend frameworks like Next.js or mobile frameworks like Flutter, the client SDK consumption patterns might need a review. While the core client logic remains similar, relying on a stable backend connection means your build pipelines must track the correct upstream source.

When you build Next.js server actions or Flutter client repositories that depend on specific PocketBase versions, verify that your dependency management respects the new infrastructure. Double-check your lockfiles and documentation links across your team to prevent onboarding friction for new developers joining your projects.

## Key takeaways

- PocketBase has moved off GitHub and the old repository is archived as read-only since October 26, 2026.
- The new official home for the repository is located at ganigeorgiev.com/pocketbase.
- There is no official GitHub mirror maintained by the author, so you must update your remote URLs.
- You must manually resubscribe on the new platform to continue receiving release notes and security alerts.

*Source and further reading: [PocketBase has moved off GitHub](https://github.com/pocketbase/pocketbase/issues/7872).*
