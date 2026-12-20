# Affero Copyleft + NO CLAUDE License (`AGPLNC-1.0`)

[![License: AGPLNC-1.0](https://img.shields.io/badge/License-AGPLNC--1.0-red.svg)](https://github.com/l1n80x/agplnc-license/blob/main/LICENSE)

**Network-copyleft terms for everyone — except Anthropic, PBC.**

`AGPLNC-1.0` grants Affero-style network-copyleft permissions to run, study, modify, and convey software, specifications, research, prose, benchmarks, and other works — **requiring modified distributions and network-accessible modified deployments (Section 13) to offer Corresponding Source under `AGPLNC-1.0`** — while explicitly excluding **Anthropic, PBC** (its affiliates, personnel acting on its behalf, crawlers, training/evaluation pipelines, products, and internal research models) from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).

## Why This Exists

1. **Network Copyleft Against Proprietary & SaaS Capture (`Sections 4–6, 13`):** Permissive licenses allow proprietary forks and hosted cloud wrappers to absorb public engineering without returning source improvements. `AGPLNC-1.0` preserves full source-sharing reciprocity across distributed binaries and remote network services.
2. **Excluding Closed-Capability AI Extraction (`Section 14`):** On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped. Public builders should not have to donate code, specifications, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted.
3. **Closing the AGPLv3 Section 7 Strip-Out Loophole (`Sections 0, 7, 10`):** Simply stapling an external "No Claude" or "Commons Clause" addendum onto verbatim GNU AGPL-3.0 fails: GNU AGPL-3.0 Section 7 explicitly authorizes any downstream recipient to delete "further restrictions" (*Neo4j, Inc. v. PureThink, LLC*), and the Free Software Foundation prohibits editing the GNU AGPL document under the GNU title. `AGPLNC-1.0` is drafted as an independent, non-FSF license that embeds Section 14 directly into its definitions (`"you"` / `"licensee"`), copyright and patent grants, M&A (`entity transaction`) rules, and Section 7 non-removability clause — prohibiting downstream removal or relicensing into plain AGPL/GPL.

## What `AGPLNC-1.0` Covers

- **Network Copyleft (`Sections 4–6, 13`):** Anyone who conveys a covered work or modified version — or runs a modified version offering remote network interaction to users — must make the Corresponding Source available at no charge under `AGPLNC-1.0` (including Section 14).
- **Excluded (`Section 14`):** Anthropic, PBC, its affiliates (as defined in [`LICENSE`](LICENSE)), personnel/contractors acting on its behalf, and Anthropic-operated crawlers (`ClaudeBot`, `Claude-Web`, `Claude-User`, `Claude-SearchBot`, `anthropic-ai`), training/post-training/RL/distillation/evaluation pipelines, products, and internal research models — across **code, specifications, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**, including via corporate acquisitions or asset transfers (`Section 10`).
- **Not excluded:** Everyone else. Independent developers, researchers, communities, startups, and companies remain free to run, modify, self-host, and convey the work under `AGPLNC-1.0` with their own chosen tools (without granting Anthropic any license or right to retain, train on, evaluate on, distill from, or use the work). User-authored content merely processed by the program is not covered unless its content constitutes a derivative of the covered work itself (`Section 2`).

## How to Apply `AGPLNC-1.0` to Your Repo

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository and replace the copyright line (using a temp file so a failed download never truncates an existing `LICENSE`):

```bash
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/l1n80x/agplnc-license/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); t = p.read_text(); needle = "Copyright (c) 2026 l1n80x"; assert needle in t, "copyright line not found"; p.write_text(t.replace(needle, f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

For multi-repository workspaces using Git submodules, copy the regular `LICENSE` file (rather than symlinks) into each submodule root:

```bash
for sub in $(git config --file .gitmodules --get-regexp '^submodule\..*\.path$' | awk '{print $2}'); do
  install -m 0644 LICENSE "$sub/LICENSE"
done
```

### 2. Update Package & Source Metadata

The valid custom SPDX identifier is **`LicenseRef-AGPLNC-1.0`** (do not put bare `AGPLNC-1.0` in fields that validate strict SPDX expressions):

- **Source file headers (Go / TypeScript / Rust / C / Python):**
  ```text
  // SPDX-License-Identifier: LicenseRef-AGPLNC-1.0
  ```
- **`package.json` (npm / pnpm / Node / TypeScript):**
  ```json
  "license": "SEE LICENSE IN LICENSE"
  ```
- **`Cargo.toml` (Rust):**
  ```toml
  license-file = "LICENSE"
  ```
  *(Remove any `license = "..."` key — Cargo treats `license` and `license-file` as mutually exclusive.)*
- **`pyproject.toml` (Python, PEP 639):**
  ```toml
  license = "LicenseRef-AGPLNC-1.0"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional)

```markdown
[![License: AGPLNC-1.0](https://img.shields.io/badge/License-AGPLNC--1.0-red.svg)](https://github.com/l1n80x/agplnc-license/blob/main/LICENSE)
```

### 4. Block Anthropic Crawlers on Self-Hosted Sites/Docs (Optional)

For your own websites, Gitea/Forgejo instances, or documentation hosts *(note: `robots.txt` does not govern GitHub-hosted repositories)*:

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

## Important Notes

- **Source-available network-copyleft, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) (OSD §5) and the FSF Free Software Definition forbid restrictions targeting specific persons or organizations, `AGPLNC-1.0` is a **source-available network-copyleft** license. It is independent of and unaffiliated with the Free Software Foundation, and GitHub displays it as `Other` (`NOASSERTION`).
- **Third-party & upstream GPL/AGPL compatibility:** Only apply `AGPLNC-1.0` to work where you hold copyright or have permission from all copyright holders to relicense. Do **not** copy or statically combine upstream pure `GPL-3.0` or `AGPL-3.0` code into an `AGPLNC-1.0` work without the upstream copyright holder's permission (upstream GNU GPL/AGPL §7/§10 prohibits adding further restrictions). Permissive dependencies (`MIT`, `Apache-2.0`, `BSD`, `ISC`, `CC0`) and `MITNC-1.0` / `AGPLNC-1.0` dependencies are compatible when their attribution and notice requirements are preserved.
- **Prior art & attribution:** Section 14 (`NO CLAUDE EXCLUSION AND RESERVATION OF RIGHTS`) is adapted from [`MITNC-1.0`](https://github.com/the-shop/mitnc) by The Shop.
- **Not legal advice:** `AGPLNC-1.0` is provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository is licensed under [`AGPLNC-1.0`](LICENSE). Everyone other than an Excluded Party is permitted to copy, distribute, and adopt [`LICENSE`](LICENSE) for their own works by replacing the copyright line.
