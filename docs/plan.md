# PromptGate plan

A learning project in Blood 0.0.28 (pre-alpha). Fake data only.

## Flow
login and limits > injection check > mask > rescan > user's cache > LLM > restore
Any masking error blocks the request.

## Threats
| Threat | Defence | What remains |
|---|---|---|
| Private data reaches the LLM | Mask, rescan, block on failure | Names we never detect |
| Prompt injection | Local rules, no tools or secrets for the LLM | New wording |
| One user sees another's data | User ID in every query and cache key | Coding mistakes |
| Leaks through logs | Log only counts and types | Host logs |
| Demo drains the free quota | Per-user and global daily limits | Demo may pause |
| Blood is pre-alpha | Pinned version, tests, fake data | Compiler memory-safety gaps |

## Known gap
The pg package uses Blood's unaudited std.crypto for part of the PostgreSQL login.
Password hashing and TLS use crypto.awslc and tls.awslc.

## Tables
users, sessions, requests, cache_entries

## Pages
Login, Try it (X-ray view), Dashboard
