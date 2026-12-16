---
title: "Next.js v15.5.31 Release: Security Fixes and Vulnerabilities"
description: "Discover what changed in the next.js v15.5.31 release, featuring critical security patches for server actions, denial of service risks, and more."
category: "News"
publishedAt: "2026-12-16T06:12:57.888Z"
updatedAt: "2026-12-16T06:12:57.888Z"
keywords: ["next.js v15.5.31 release","next.js security advisories","next.js patches","next.js vulnerability fixes","vercel next.js updates"]
tags: ["Next.js","Security","Web Development","Releases"]
faqs: [{"q":"What is included in the next.js v15.5.31 release?","a":"This release contains targeted security fixes for multiple high and moderate severity advisories affecting the App Router, middleware, image optimization, and build configurations."},{"q":"Which high-severity vulnerabilities were patched?","a":"Patches include fixes for platform credential disclosure via Server Action redirect chains, unsafe distDir build artifact exposures, and denial of service vectors in streaming Route Handlers and Image Optimization."},{"q":"Does this release affect self-hosted Next.js instances?","a":"Yes, specific fixes address denial of service vulnerabilities in self-hosted Next.js image optimization setups, making upgrades necessary for self-hosted environments."},{"q":"How can I update my project to this version?","a":"You can update your project by modifying your package.json file to require version 15.5.31 of Next.js and running your package manager's update command."}]
lane: "trending"
---

Security updates are critical for maintaining production web applications, and the next.js v15.5.31 release brings a series of essential patches for various vulnerabilities. As developers managing multiple deployments, keeping dependencies up to date helps prevent credential leaks, denial of service attacks, and authorization bypasses. This release addresses several high and moderate severity advisories reported in the App Router, image optimization pipelines, and middleware configurations. Analyzing these updates allows development teams to secure their codebases effectively and evaluate whether their current architecture is exposed to any of these attack vectors.

## Overview of the Next.js v15.5.31 Release

The official release notes for vercel/next.js v15.5.31 outline multiple security fixes addressing vulnerabilities across different components of the framework. These patches range from high-severity issues involving credential exposure and denial of service to moderate-severity concerns affecting cross-site scripting and authorization. Understanding the scope of these updates is the first step toward planning an immediate upgrade cycle for your web applications. Because many of these vulnerabilities target core server features like the App Router, Route Handlers, and Image Optimization, running older versions can leave production servers vulnerable to exploitation.

Maintaining a secure Next.js environment requires keeping track of underlying dependencies, especially when self-hosting applications or configuring custom build setups. The vulnerabilities patched in this release affect distinct architectural layers, meaning that even applications with robust business logic might still be exposed if their routing or asset management layers are outdated. Reviewing the specific advisory categories helps developers prioritize which projects require immediate patching.

## High Severity Security Fixes

The high-severity advisories patched in this release address critical flaws that could lead to data exposure or service disruption. One major fix resolves platform credential disclosure via Server Action redirect chains in the Next.js App Router. This vulnerability could inadvertently leak sensitive configuration data during specific redirection workflows. Another critical issue involves an unsafe distDir configuration that exposes private build artifacts and Server Action encryption keys, potentially compromising the cryptographic integrity of server actions across the application.

Denial of service vectors have also been mitigated in this version. The framework now properly handles unauthenticated denial of service risks associated with automatic HEAD handling of streaming Route Handlers. Additionally, image processing pipelines received two important patches for denial of service vulnerabilities: one in Next.js Image Optimization via crafted TIFF images, and another specific to self-hosted Next.js image optimization setups. For developers deploying custom image optimization servers, applying these fixes is vital to prevent resource exhaustion attacks.

## Moderate Severity Vulnerabilities and Patches

Beyond the high-severity items, the release includes fixes for moderate-severity security concerns. Cross-site scripting vectors via cross-origin link prefetch in the Next.js App Router have been addressed to prevent malicious scripts from executing through speculative navigation behaviors. Authorization bypass risks in Next.js middleware, specifically through proxy implementations utilizing duplicate query parameters, have also been secured. This ensures that custom authentication checks cannot be circumvented simply by manipulating query strings.

Furthermore, Turbopack font fetching behavior has been updated to prevent issues related to trusting compromised certificate authorities during font asset retrieval. While these moderate-severity items might seem less critical than credential disclosure, they still represent significant attack surfaces that malicious actors can exploit. Developers working with complex routing rules and custom middleware should thoroughly verify how duplicate query parameters are evaluated in their applications.

## Practical Steps for Upgrading Your Applications

When upgrading to the latest version, developers should follow a structured approach to ensure stability. Begin by checking your current package.json configuration and updating the Next.js dependency to the patched version using your package manager of choice. If you manage multiple projects or compare architectures against other setups, you might find related insights in our notes on /blog/nextjs-16-5-0-release-updates or our general overview on /blog/api-development-nextjs.

To update your dependency securely, run the standard installation command for your package manager:

```json
{
  "dependencies": {
    "next": "15.5.31",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  }
}
```

After updating the package version, run your test suite, verify build artifacts, and ensure that custom image optimization servers or middleware functions behave as expected under load.

## Key takeaways

- The next.js v15.5.31 release addresses multiple high and moderate severity security advisories.
- High-severity patches resolve platform credential disclosures, unsafe distDir exposures, and denial of service risks in streaming Route Handlers and Image Optimization.
- Moderate-severity fixes cover cross-origin link prefetch XSS, middleware authorization bypasses via duplicate query parameters, and Turbopack font fetching issues.
- Upgrading immediately is strongly recommended for all production deployments utilizing the App Router, custom image optimization, or middleware.
- Always test your build artifacts and middleware logic after applying security upgrades to guarantee uninterrupted application performance.

*Source and further reading: [next.js v15.5.31 release](https://github.com/vercel/next.js/releases/tag/v15.5.31).*
