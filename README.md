# ai-poc-lab

Security research notes: one directory per vulnerability, each with a PoC,
architecture ports where relevant, an operational mitigation script, and a
notes.md with mechanism, affected range and a reproduction evidence chain.

## Entries

- `CVE-2026-145930-dirtywrap/`: kTLS sk_msg cursor wrap, local privilege
  escalation via read-only file page-cache overwrite (root through /bin/su)

## Rules

- Only run anything here on systems you own or are explicitly authorized
  to test.
- Material is for research and defense. No warranty.
