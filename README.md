# ai-poc-lab

Security research lab: one directory per vulnerability, laid out so a
reader can tell at a glance what an artifact is and which environments it
was verified on.

## Layout convention (per vulnerability directory)

- `README.md`: index, applicability table, provenance and disclosure
  credits
- `analysis.md`: maintained technical writeup (mechanism, affected range,
  mitigation catalog)
- `exploit/`: PoC scripts, named by payload architecture (poc-x86_64.py,
  poc-arm64.py); destructive lab artifacts for disposable guests
- `mitigation/`: defenses applicable to affected hosts
- `validation/<environment>/`: one directory per tested environment, with
  its evidence record and any environment-specific helper scripts

## Entries

- `CVE-2026-145930-dirtywrap/`: kTLS sk_msg cursor wrap (Dirty Wrap),
  local privilege escalation via read-only file page-cache overwrite

## Rules

- Only run anything here on systems you own or are explicitly authorized
  to test.
- Material is for research and defense. No warranty; see LICENSE for what
  it covers.
