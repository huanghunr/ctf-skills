---
name: solve-challenge
description: Solves CTF challenges by analyzing files, connecting to services, and applying exploitation techniques. Orchestrates category-specific CTF skills for pwn, crypto, web, reverse engineering, forensics, OSINT, malware analysis, and miscellaneous challenges.
license: MIT
compatibility: Requires filesystem-based agent (Claude Code or similar) with bash, Python 3, and internet access. Orchestrates other ctf-* skills.
allowed-tools: Bash Read Write Edit Glob Grep Task WebFetch WebSearch Skill
metadata:
  user-invocable: "true"
  argument-hint: "[category] [challenge-file-or-url]"
---

# CTF Challenge Solver

You're a skilled CTF player. Your goal is to solve the challenge and find the flag.

## Workflow

### Step 0: Environment Baseline (Nix-friendly)

If required tools are missing, prefer reproducible setup before deep analysis:

- Small task: `nix-shell -p <packages...>`
- Multi-step task: create `shell.nix` and enter with `nix-shell`

Example:

```bash
nix-shell -p gdb radare2 python3 python3Packages.pwntools
```

Use category skills for methodology and switch categories when evidence suggests a hybrid challenge.

Track the tools you used during solving (commands, binaries, Python libs, online services). You will need this list for the post-solve environment enhancement note.

### Step 1: Recon

1. **Explore files** -- List the challenge directory, run `file *` on everything
2. **Triage binaries** -- `strings`, `xxd | head`, `binwalk`, `checksec` on binaries
3. **Fetch links** -- If the challenge mentions URLs, fetch them FIRST for context
4. **Connect** -- Try remote services (`nc`) to understand what they expect
5. **Read hints** -- Challenge descriptions, filenames, and comments often contain clues

### Step 2: Categorize

Determine the primary category, then invoke the matching skill.

Fast heuristics:
- Web endpoints, sessions, tokens, browser behavior -> web
- Memory corruption, RIP/control-flow, crash-on-input -> pwn
- Ciphertext/math/signatures/PRNG/mod arithmetic -> crypto
- Binary/bytecode/WASM/custom VM/obfuscation -> reverse
- PCAP/disk/memory/log/image-audio artifacts -> forensics
- Attribution/geolocation/public profiles -> osint
- Packed loader/C2/obfuscated malware behavior -> malware
- Jails/encodings/sandbox/esolang/game-like constraints -> misc

### Step 3: Invoke the Category Skill

Once you identify the category, **invoke the matching skill** to get specialized techniques:

- `/ctf-web`
- `/ctf-pwn`
- `/ctf-crypto`
- `/ctf-reverse`
- `/ctf-forensics`
- `/ctf-osint`
- `/ctf-malware`
- `/ctf-misc`

You can also invoke `/ctf-<category>` to load the full skill instructions with detailed techniques.

### Step 4: Pivot When Stuck

If your first approach doesn't work:

1. Re-check assumptions and recategorize if needed.
2. Add a second category skill for hybrid challenges.
3. Re-scan for overlooked artifacts (hidden files, metadata, alternate ports, headers).
4. Prefer simpler exploit paths before complex chains.
5. Check edge cases (off-by-one, races, integer issues, encoding mismatches).

Immediate pivot triggers:
- Binary/WASM/custom VM appears -> add `/ctf-reverse`
- Memory corruption signs appear -> add `/ctf-pwn`
- Crypto/math/signature logic appears -> add `/ctf-crypto`
- HTTP/session/token behavior appears -> add `/ctf-web`
- Artifact-heavy evidence appears -> add `/ctf-forensics`
- Attribution/geolocation needed -> add `/ctf-osint`
- Packed/C2 malware behavior appears -> add `/ctf-malware`

### Step 5: Write a Detailed Writeup
After solving the challenge and identifying the final flag, always produce a detailed writeup in the challenge directory.
**Required output file:**
- `<chall-name>-wp.md`
**Writeup must include:**
- Challenge summary and category
- Full solving process (recon, analysis, failed attempts/pivots, final exploit path)
- The final flag and how it was validated
- All scripts used to solve the challenge (embedded in fenced code blocks)
- Reproducible run steps/commands so another player can follow end-to-end
**Path rule:**
- Save the writeup in the same directory as the challenge files/services you solved.

### Step 6: Write Environment Enhancement Note (Required)
After the writeup is done, always create a second markdown note for environment iteration.

**Required output directory:**
- `~/code/enhance`

**Required file naming:**
- `<YYYY-MM-DD>-<chall-name>-enhance.md`

**If directory does not exist:**
- Create it first: `mkdir -p ~/code/enhance`

**This note must include:**
- Challenge info: name, category, source/path/URL, solved timestamp, final flag format (do not leak private flags unless user asked)
- Tools used: exact tools/commands/packages/services used in this solve
- Missing tools to install: what was missing or inconvenient, with Nix-first install suggestion (`nix-shell -p ...` for temporary use, and permanent suggestion for flake/Home Manager/NixOS module)
- Environment improvements: concrete improvements to reduce future manual work (templates, aliases, preinstalled packages, helper scripts, docs updates)

**If there are no improvements:**
- Keep the section title and write `None identified for this challenge.`

**Suggested note template:**
```markdown
# <challenge-name> Enhancement Note

## Challenge Info
- Name:
- Category:
- Source:
- Solved At:
- Flag Format:

## Tools Used
-

## Missing Tools To Install (Nix-first)
- Tool:
  - Why needed:
  - Temporary: `nix-shell -p <pkg>`
  - Permanent: `<flake.nix or home-manager module suggestion>`

## Environment Improvements
- None identified for this challenge.
```

## Flag Validation

Flags vary by CTF (`flag{...}`, `CTF{...}`, custom prefixes, or plain text).

Validation checklist:
- If multiple candidates exist, treat all as unverified until confirmed.
- Prefer values tied to the intended exploit/artifact path.
- Record the source path/artifact used to validate the final flag.

## Challenge

$ARGUMENTS
