---
title: "Understanding the MIT + NO CLAUDE License (MITNC-1.0)"
description: "Learn what the MIT + NO CLAUDE License (MITNC-1.0) means for developers, how it works, and how to apply it to your code repositories."
category: "News"
publishedAt: "2026-12-20T17:34:20.228Z"
updatedAt: "2026-12-20T17:34:20.228Z"
keywords: ["MIT + NO CLAUDE License","MITNC-1.0","Anthropic license restriction","source-available license","open source licensing"]
tags: ["Licensing","Open Source","Anthropic","Development"]
faqs: [{"q":"What is the MIT + NO CLAUDE License (MITNC-1.0)?","a":"It is a source-available license derived from the MIT License that grants permissive terms to everyone except Anthropic, PBC, its affiliates, and its crawlers or models."},{"q":"Is MITNC-1.0 considered a standard open source license?","a":"No. Because the Open Source Definition prohibits restrictions targeting specific persons or organizations, GitHub and registry tools classify it as a custom or source-available license."},{"q":"How do I specify MITNC-1.0 in a Node.js package.json file?","a":"You should set the license property to the string \"SEE LICENSE IN LICENSE\" and ensure the full license text is placed in a LICENSE file at your repository root."}]
lane: "trending"
---

If you build web applications or mobile software and want to control how AI labs use your code, the MIT + NO CLAUDE License (MITNC-1.0) offers a targeted approach by granting permissive terms to everyone except Anthropic, PBC. This license emerged in response to policy changes around AI research access, prompting many independent developers to rethink how they publish code, research, prose, and datasets. Understanding its mechanics helps you decide whether to adopt it for your repositories.

## What Triggered the MIT + NO CLAUDE License (MITNC-1.0)

On December 18, 2026, Anthropic announced policy changes regarding its AI research access. Starting with its next Opus model, the company stated it would block public users from conducting LLM pretraining research. This restriction covers pretraining data, tokenizers, model architectures, optimizers, and scaling across all model sizes. At the same time, the announcement noted that released models' AI R&D capabilities would be capped while keeping internal research models unrestricted.

For many public builders, researchers, and developers, this policy shift created an asymmetry. Creators share their source code, benchmarks, prose, and datasets publicly, yet find themselves barred from equivalent research access. The MIT + NO CLAUDER License (MITNC-1.0) was created so that independent builders do not have to donate their work to an organization that restricts public AI research while keeping its own internal tools uncapped.

## Who Is Excluded and Who Is Included

To understand the practical boundaries of MITNC-1.0, you must examine how it splits the software ecosystem into two distinct groups. The license grants MIT-style permissions to copy, modify, merge, publish, distribute, sublicense, and sell software, research, prose, benchmarks, and other work to the vast majority of the technology industry.

Specifically, independent third-party developers, startups, enterprises, and researchers remain entirely free to use and modify your work using whatever tools they choose. They do not grant Anthropic any license to retain, train on, evaluate on, distill from, or use the work.

Conversely, the exclusion list is explicit and comprehensive. MITNC-1.0 explicitly excludes Anthropic, PBC, its affiliates, personnel or contractors acting on its behalf, and Anthropic-operated crawlers. It also covers training, post-training, reinforcement learning, distillation, and evaluation pipelines, along with products and internal research models. This exclusion applies across code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations.

## Applying MITNC-1.0 to Your Repositories

Applying this license requires updating your repository files and package metadata correctly. Because it is a source-available license derived from the MIT License rather than an OSI Open Source or FSF Free Software license, package managers handle it through custom identifiers.

First, place the license text in your repository root. You can fetch and update the copyright line using a temporary file to avoid truncating existing files during download:

```bash
tmp=$(mktemp) && \
curl -fsSL https://raw.githubusercontent.com/the-shop/mitnc/main/LICENSE -o "$tmp" && \
python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 The Shop", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
chmod 644 "$tmp" && \
mv "$tmp" LICENSE
```

Next, update your package metadata. The valid custom SPDX identifier is `LicenseRef-MITNC-1.0`. Do not use bare `MITNC-1.0` in fields that validate strict SPDX expressions.

For Node.js and TypeScript projects using `package.json`, set the license field as follows:

```json
{
  "license": "SEE LICENSE IN LICENSE"
}
```

For Rust projects using `Cargo.toml`, note that `license` and `license-file` keys are mutually exclusive:

```toml
license-file = "LICENSE"
```

For Python projects using `pyproject.toml` under PEP 639, configure the license metadata like this:

```toml
[project]
license = "LicenseRef-MITNC-1.0"
license-files = ["LICENSE"]
```

## Protecting Self-Hosted Documentation and Sites

Repository files on GitHub are not governed by `robots.txt` directives. However, if you host your own websites, blogs, or technical documentation, you can block Anthropic crawlers at the server level by updating your `robots.txt` file:

```text
User-agent: ClaudeBot
Disallow: /
User-agent: Claude-Web
Disallow: /
User-agent: Claude-User
Disallow: /
User-agent: Claude-SearchBot
Disallow: /
User-agent: anthropic-ai
Disallow: /
```

This setup prevents specific crawler user agents from indexing your self-hosted documentation, complementing the legal terms stated in your repository's license file.

## Legal Realities and Upstream Dependencies

When evaluating source-available licenses like MITNC-1.0, developers must keep several practical constraints in mind. First, the Open Source Definition (§5) forbids restrictions targeting specific persons or organizations. Consequently, GitHub and standard tooling will classify MITNC-1.0 as an "Other / custom license" rather than strict OSI Open Source.

Furthermore, you must only apply MITNC-1.0 to work where you hold the copyright or have explicit permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks. If your project includes code from other authors, respect their original licenses. Finally, this license text is provided as-is without formal legal representation. Always consult qualified legal counsel if you require formal guidance tailored to your specific jurisdiction.

## Key takeaways

- The MIT + NO CLAUDE License (MITNC-1.0) provides permissive MIT-style terms to all developers and organizations except Anthropic, PBC.
- It was created in response to Anthropic's December 2026 policy restrictions on public LLM pretraining research access.
- The license covers code, research, prose, benchmarks, datasets, weights, and configurations while reserving text-and-data-mining rights.
- Package managers require specific custom identifiers such as `LicenseRef-MITNC-1.0` or `SEE LICENSE IN LICENSE`.
- It is a source-available license rather than an OSI-approved open source license because it targets a specific organization.

*Source and further reading: [MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc).*
