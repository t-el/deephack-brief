# Deep Hack Brief: Report Style Guide

The spec every daily report follows. If it isn't in this file, it isn't part of the format. Reference example: `content/reports/2026-11-27.md`.

Audience: reverse engineers, exploit developers, anti-cheat and game-security engineers, malware analysts, emulator and modding devs. Assume they know what an IOCTL, a vtable, IL2CPP metadata or a syscall stub is. Don't explain basics; explain mechanisms.

## 1. File

- Path: `content/reports/YYYY-MM-DD.md` (date in **Africa/Casablanca**, the morning of publication).
- One report per day. If the file already exists, update it rather than creating a second one.
- UTF-8, LF line endings, **no raw HTML** (Goldmark `unsafe = false` strips it). Use fenced code blocks with a language tag (`c`, `cpp`, `asm`, `text`, `python`, `csharp`).

## 2. Front matter (YAML, exact keys)

```yaml
---
title: "Deep Hack Brief — Nov 27, 2026: <2–3 biggest stories, ≤ 110 chars after the colon>"
date: 2026-11-27T08:00:00+00:00        # ISO 8601 with offset, never in the future at build time
lastmod: 2026-11-27T08:00:00+00:00
description: "<140–160 char SEO summary naming the top 3–4 stories>"
summary: "<1 sentence, ≤ 200 chars, shown on list pages>"
tags: ["Anti-Cheat", "Windows Kernel", "Ghidra"]   # 5–10, reuse existing tags, Title Case
categories: ["Daily Report"]                       # always exactly this
keywords: ["<3–6 search phrases, e.g. CVE ids, driver names, tool versions>"]
ShowToc: true
TocOpen: false
draft: false
---
```

Quote every string. No trailing commas. No `cover:` key needed: a cover image is generated from the title and date at build time.

Suggested tag vocabulary: `Anti-Cheat`, `BYOVD`, `Windows Kernel`, `Game Modding`, `Static Recompilation`, `Emulation`, `Console Scene`, `Unreal Engine`, `Unity IL2CPP`, `Frida`, `IDA Pro`, `Ghidra`, `Binary Ninja`, `x64dbg`, `Cheat Engine`, `Malware Analysis`, `Exploit Analysis`, `CVE`, `Fuzzing`, `Firmware`, `AI Security`, `AI x RE`, `MCP`, `Project Zero`.

## 3. Body: section order (H2 headings, exact text)

1. `## TL;DR`: 4–6 bullets, one per item, **bold the actor/artifact**, one sentence each with the key technical fact (CVE id, driver name, version, primitive).
2. `## Top stories`: 3–5 stories ranked by technical significance. Each story:
   ```markdown
   ### N. <Plain technical headline>

   **What happened.** 2–4 sentences: who, what, when, affected versions, fix status.

   **How it works.** The technical deep dive, 150–400 words. Go as low as the public research goes:
   structures and offsets, IOCTL codes and input layouts, call flows (A → B → C), flags and status codes,
   and pseudocode-level explanation in a short fenced block (paraphrased or quoted with attribution, ≤ 15 lines).
   Mark inferences as inferences.

   **Defender's view.** 2–4 sentences: detection opportunities, mitigations, what to patch or block, open questions.

   **Sources:** [Researcher/Publisher](url) · [Advisory/Code](url)
   ```
3. `## Tooling and releases`: 2–6 bullets on RE / modding / emulation tool releases (IDA, Ghidra, Binary Ninja, Frida, x64dbg, Cheat Engine, dnSpyEx, Il2CppDumper, UE4SS, emulators, recomp toolchains). Version number, what changed that matters technically, link to release notes.
4. `## CVE and exploit corner`: 2–5 bullets: CVE id, product and versions, bug class, exploited-in-the-wild status (cite CISA KEV or vendor), patch. Root cause in one sentence when known.
5. `## AI x RE`: 1–3 items on AI-assisted reverse engineering and vulnerability research: LLM decompilation, MCP-driven Ghidra/IDA/Binary Ninja agents, benchmarks, AI-found bugs, agentic offensive tooling seen in the wild. Give numbers and methodology, and say what is and isn't proven.
6. `## Reading list`: 3–6 bullets of worthwhile deeper material (papers, talks, long write-ups), each with one line on why to read it. Older items allowed here.
7. `## Sources`: full list, `- Publisher — [Title](url) (Mon D, YYYY)`.
8. Closing italic line: `*Defensive and educational analysis of public research. No working cheats, piracy links or weaponized exploit code. Drafted with AI assistance from the sources above and reviewed for accuracy.*`

Length: 1,800–3,000 words. Dense beats long.

## 4. Story selection

- News from the **last 24–72 hours** (this is a niche with a slower news cycle than mainstream tech). Older items only as context or in the Reading list.
- Priority: new technical write-ups with root cause (Project Zero, researcher blogs, conference talks) > anti-cheat / kernel driver research > in-the-wild exploitation with technical detail > AI x RE results with real methodology > major tool releases > console/emulation/recomp milestones > game-modding scene news.
- Mix: at least one anti-cheat or game-security item and one AI x RE item per report when the news allows. Don't run more than 2 items from the same researcher or vendor.
- Skip: rumor without a primary source, cheat sellers' marketing, "undetected" claims, leaks of proprietary builds, drama.

## 5. Sourcing rules

Cite **primary sources first**, and every story needs at least one:

- Researcher blogs and write-ups (e.g. Project Zero, individual researcher sites, vendor research labs).
- Code and releases on GitHub/GitLab (README, release notes, commits); link to the repo, never to a binary download.
- Papers (arXiv, USENIX, IEEE S&P, CCS, NDSS) and conference talks (Black Hat, DEF CON, REcon, OffensiveCon, 44CON, CCC).
- Vendor advisories, MSRC, CERT/CC, NVD, CISA KEV.
- Official tool release notes (Hex-Rays, Vector 35, NSA Ghidra, frida.re).

Secondary sources (allowed as support, never alone for technical claims): The Hacker News, BleepingComputer, SecurityWeek, Ars Technica, The Record, Wccftech/TechPowerUp for scene news, r/ReverseEngineering and r/netsec threads (link the underlying write-up instead when there is one).

Community forums such as **UnknownCheats or similar scene boards: news-level only** (that a write-up or tool exists, what it claims). Never link cheat downloads, loaders, "undetected" offerings or paid cheat providers. Forum write-ups get a caveat ("community write-up, not independently verified").

Accuracy:

- Never invent numbers, offsets, IOCTL codes, CVE ids, quotes, dates or URLs. If it isn't in a source, leave it out.
- Attribute claims ("the researcher says…", "Accenture assesses…"). Separate confirmed facts from vendor marketing and from inference.
- Canonical URLs only (no tracking params, no AMP).

## 6. Safety line (non-negotiable)

- Explain techniques at the level of the public write-up; **don't add** working exploit chains, shellcode, bypass instructions, signature evasion steps or cheat code.
- Pseudocode illustrates root cause and must not be a drop-in PoC.
- No piracy: no links to ROMs, game dumps, leaked builds, FPKG/warez sources, or "how to pirate" guides. Scene news about jailbreaks and emulators is fine at the research/news level.
- No doxxing of researchers, cheat devs or players.

## 7. Voice

- Precise, terse, technical. Active voice. Use the correct term (e.g. "arbitrary kernel R/W primitive via METHOD_BUFFERED IOCTL", not "hacking the kernel").
- Neutral and skeptical: no hype ("insane", "game-changing"), no cheering for attackers.
- Explain why a mechanism matters to defenders and builders.

## 8. Publishing checklist

- [ ] Filename date = front matter date (Casablanca), date not in the future
- [ ] Section headings exactly as in §3
- [ ] Each top story has What happened / How it works / Defender's view / Sources
- [ ] Every claim sourced; no raw HTML; no binary, piracy or cheat links
- [ ] `hugo --minify` builds with no errors
- [ ] Commit message: `report: YYYY-MM-DD`, pushed to `main` (this triggers the Pages deploy)
