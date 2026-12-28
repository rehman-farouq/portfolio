---
title: "Check if Claude's trojan ran on your device"
description: "Learn how to use open-source audit scripts to check if Claude's hidden device check ran on your system and inspect local logs safely."
category: "News"
publishedAt: "2026-12-28T23:06:33.446Z"
updatedAt: "2026-12-28T23:06:33.446Z"
keywords: ["Check if Claude's trojan ran on your device","Claude Desktop hidden device check","Umber Finch check tool","Anthropic security audit script","Claude Desktop security update"]
tags: ["security","claude","python","privacy"]
faqs: [{"q":"What was the Umber Finch module in Claude Desktop?","a":"Umber Finch was an encrypted background module discovered inside Claude Desktop versions like 20.3155.1. Anthropic stated it was part of a limited test to catch account resellers, which has since been removed in version 20.3155.2."},{"q":"Does the audit script connect to the internet?","a":"No. The audit script operates entirely offline by reading local JSON records and application log files stored on your machine, ensuring no data is transmitted during the check."},{"q":"What does it mean if the script finds no trace?","a":"Finding no trace does not guarantee that the check never ran. Because logs rotate and servers do not always trigger every recording phase, missing files may simply reflect standard log cleanup or inactive remote switches."}]
lane: "trending"
---

If you installed Claude Desktop on your machine and want to verify whether a controversial background routine touched your file system, you can now **check if Claude's trojan ran on your device** using community-built audit scripts. In December 2026, developers analyzing the application bundle uncovered an encrypted module codenamed Umber Finch. While Anthropic engineers explained that the routine was intended as a limited test to detect account farms and resellers without reading chat transcripts, the lack of upfront disclosure triggered widespread privacy concerns. Version 20.3155.2 officially removed the module, but local audit utilities allow developers to inspect historical log lines and records to see if the routine ever executed on their hardware.

## Understanding the Umber Finch Discovery

The background inspection mechanism became public knowledge after security researchers and developers, including LiteLoaderCC and WildVariable, dissected the application package. They found that the official macOS build of version 20.3155.1 contained an encrypted component. According to technical findings, Anthropic's servers could unlock this module after a user signed in, allowing the application to collect specific hardware and system details.

Subsequent community investigations by auditors like B1anYu and Kingy AI mapped out the exact file traces and log signatures left behind by the routine. Because the application bundled these capabilities inside the standard distribution before turning them on remotely via a flag stored in a configuration file named `fcache`, developers needed a reliable way to audit their personal machines for signs of execution.

## How the Audit Script Works

The `umber-finch-check` utility written by Rokas provides a structured approach to analyzing your local file system for traces of the inspection module. The script is designed to be read through and then executed using Python 3.9 or newer. Crucially, the script operates entirely offline. It only reads local records and logs without making external network requests, ensuring that your audit process does not leak any telemetry back out.

To run the basic check, you simply download the script and execute it in your terminal:

```bash
python3 umber_finch_check.py
```

The script evaluates potential file paths depending on your operating system:
- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` or `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

## Tracing Execution States and Log Signatures

The audit utility searches for specific JSON record files and log statements to determine how far the inspection routine progressed on your system. Understanding these markers helps distinguish between a dormant installation and an active scan.

The script looks for three distinct state markers:
1. `umber-finch.json`: Written just before the first request to the server if the check is switched on for your specific account.
2. `umber-finch-2.json`: Created during the Apple attestation step after the server sends the decryption key on macOS.
3. `umber-finch-3.json`: Saved only after the final report request successfully completes and is accepted by the server.

In addition to these JSON files, the script scans application logs for the exact string `[umber-finch] worker forked`. This indicates that the worker process actually spawned. However, developers should note that finding no trace is not absolute proof that nothing happened. Log rotation, manual deletion, or missing server requests for the second and third records mean that some environments might lack persistent files even if a check was evaluated.

## Interpreting Results and Verifying Code

When running community scripts against proprietary desktop applications, understanding the limitations of static analysis is vital. The audit tool cannot recover the contents of past telemetry reports, and it cannot confirm execution on Windows or Linux environments with the same certainty as macOS builds because the initial code audit focused heavily on the macOS app bundle structure found in `app.asar`.

If you inspect the findings and notice output pointing to active records, maintain caution when sharing logs publicly. Analysts recommend removing local user paths and avoiding the publication of the raw record files themselves, as they can contain sensitive keys or a hashed representation of your account ID. If you encounter unexpected behavior, opening an issue on the repository with sanitized output helps the developer community refine our collective understanding of these background routines.

## Key takeaways

- Open-source Python scripts allow you to safely inspect local application directories for traces of hidden inspection modules without connecting to the network.
- The Umber Finch module was embedded in specific versions of Claude Desktop and could be unlocked remotely via server-side flags.
- Log rotation and missing server requests mean that a clean scan does not guarantee the module never interacted with your device.
- Always sanitize your log outputs and remove personal identifiers or account hashes before sharing diagnostic details publicly.

*Source and further reading: [Check if Claude's trojan ran on your device](https://github.com/LayoutXML/Umber-Finch-check).*
