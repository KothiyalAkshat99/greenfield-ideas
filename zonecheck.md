# zonecheck — DNS zone file linter, diff and converter (Go, std only, offline)

**Domain:** ops / sysadmin · **Depth:** 4/5

**Persona:** Bogdan, 41, the senior sysadmin at a small regional ISP and hosting company in Cluj (8 staff). They host
DNS for about 400 customer domains in BIND zone files, edited by hand by three people over 15 years. Last year a
missing trailing dot in an MX record (`mail.client.ro` → `mail.client.ro.client.ro`) broke a customer's email for a
weekend. He wants a checker in the commit hook of their zone-file repo, a reviewer-friendly diff, and help with the
reverse zones. He writes terse English and pastes zone lines.

**Why not an existing tool:** `named-checkzone` only says whether BIND will load the file, not whether the data makes
sense. It can't diff semantically, and its messages are cryptic for the juniors. The web DNS checkers query live DNS,
after the damage is done. ldns tools aren't installed on their bastion and nothing can be installed there.

## Product thinking

**Vision.** Treat zone files as data: parse them exactly as BIND does, catch the mistakes that bite (dangling names,
CNAME conflicts, serial not bumped, glue missing, mail records broken), show changes the way a reviewer thinks (per
RRset), and do the boring work (serial bumps, reverse zones, canonical formatting) safely, offline, in a commit hook.

**Who uses it and why.**
- Bogdan: owns the DNS.
- Two juniors (Ioana, Radu): make the edits.
- The commit hook: blocks bad changes.
- The customer-support person: answers "did you change my DNS?" with a diff.

**Core domain model.**
- `Zone`: origin, default TTL, includes, view.
- `Name`: a sequence of wire-format labels (bytes), compared case-insensitively ASCII-only and printed with escapes.
- `RR`: owner, TTL, class, type, RDATA as typed fields.
- `RRset`: owner + type + class, with TTL consistency.
- `Lint rule`: id, severity, message, location `file:line`.
- `Diff`: RRset-level added, removed and changed.
- `Policy`: rule config, disabled rules, per-zone exceptions.

**What makes it grow over months.**
- Each customer's zone brings a new record type or a BIND-ism ($GENERATE, odd TTL syntax).
- The team's workflow needs diffs, serial bumps and safe in-place edits.
- Reverse zones for the new IPv6 range.
- Mail deliverability work (SPF, DMARC, MX).
- Split-horizon views for internal hosts.
- 400 zones in one hook run.

**Hard technical cores.**
- RFC 1035 master-file grammar as BIND implements it:
  - parentheses spanning lines with comments inside;
  - an owner left blank meaning "previous owner";
  - TTL and class in either order and both optional;
  - TTL units `1h30m`;
  - `@` and relative names;
  - `$ORIGIN` changes mid-file;
  - `$INCLUDE file origin`;
  - `$GENERATE 1-254 $ PTR host-${0,3,d}.example.ro.`;
  - `\DDD` and `\.` escapes inside labels;
  - TXT with multiple quoted strings, a >255-char string split rule, and `\"` escapes;
  - SOA timers.
- RDATA types: A, AAAA (all textual forms incl. `::ffff:1.2.3.4`), CNAME, MX, NS, SOA, TXT, SRV, CAA (flags, tag,
  quoted value), PTR, NAPTR, TLSA, plus the RFC 3597 unknown-type `\# len hex` form.
- Canonical name comparison and ordering (RFC 4034 §6.1 canonical order: label-by-label from the right, bytes
  lowercased).
- SOA serial arithmetic (RFC 1982, YYYYMMDDnn convention, wraparound).
- Reverse zone generation with IPv6 nibble format.
- SPF parsing and DNS-lookup counting within the zones it knows.
- Idempotent canonical printing that preserves comments where possible.
- Performance on 1M-record zones.

**Done at month 10.** `zonecheck` parses every zone they have exactly like BIND, lints with clear `file:line`
messages and per-zone exceptions, diffs by RRset, bumps serials safely, generates and checks reverse zones (v4 + v6),
checks mail records, handles includes and internal/external views, runs over 400 zones in seconds in a commit hook,
and has a README the juniors use.

**Prompt guards.**
- Turn 1: "the zone files are in zones/ in the project folder".
- No live DNS queries. Bogdan says so up front ("this box can't do DNS lookups anyway").
- No DNSSEC signing and no mention of keys. TLSA/CAA records are just data.
- Customer domains are synthetic (`*.example.ro`, `client-a.ro.test`).

**Product over months:** parse + list + basic lint → more lint + canonical print → diff → serial bump + safe in-place
edit → case, escapes, IDN (clash) → reverse zones → includes + views (clash) → mail records → 400 zones speed, drop a
noisy rule → refactor + handover.

**Planted clashes (X):**
- **X1 (s1 → s5): names as text strings.** s1–s4 zones are plain ASCII lower-case, so the natural design keeps names
  as the text written in the file (after making them absolute) and compares strings. s5 brings:
  - `WWW.Client-A.ro.` vs `www.client-a.ro.`, which are the same name, so a CNAME-and-other-data conflict is missed;
  - a label with an escaped dot `office\.cluj.client-a.ro.` (one label containing a dot, not two labels), so string
    splitting on "." creates a non-existent subdomain and a false "missing glue";
  - `\032` (space) inside a label;
  - IDN customer names (`cafenea-bună.ro` given as punycode `xn--cafenea-bun-xxx.ro`), which the juniors write in
    UTF-8 by mistake (BIND rejects it; a judgement call: error + suggested punycode).

  Names must become label sequences with escape-aware parsing and case-insensitive comparison. That touches lint,
  diff and sort order (the canonical order differs from string order).
- **X2 (s1 → s7): one file = one zone.** Up to s6 each file is a self-contained zone. In s7 the real repo has:
  - `$INCLUDE common/mx.inc` with a different origin parameter;
  - includes nested 3 deep;
  - the same zone `client-b.ro` in `views/internal/` and `views/external/`, with different A records for `intranet`,
    and checks that must run per view;
  - a diff that has to say which view changed;
  - lint locations that must point to the included file's line, not the parent's.

  The parse-one-file model and `file:line` reporting break.

**Fixtures:**
- `fixtures/gen_sN.py` generates zone files from a record model with a formatting mutator (random TTL/class order,
  parens, comments, relative and absolute names, blank owners) plus planted mistakes.
- truth.json holds the parsed RR set (canonical presentation, sorted in canonical order), lint findings
  (rule, owner, type, file, line), diffs and reverse zones.
- truth is cross-checked locally with `named-checkzone -D` when BIND is available on the fixture machine; otherwise
  it comes from our generator's model.

**Test surface:**
- `zonecheck list ZONEFILE [--origin O]` prints CSV: owner, ttl, class, type, rdata (canonical).
- `zonecheck lint FILE|DIR` prints CSV: severity, rule, file, line, owner, type, message. Exit 0/1/2.
- `zonecheck diff OLD NEW`, `zonecheck fmt`, `zonecheck bump`, `zonecheck reverse`, `zonecheck mail DOMAIN`.

## Roadmap

| # | Session theme (product move) | Turn-1 sketch | Hidden checks / traps | Fixtures | Planned turn mix |
|---|---|---|---|---|---|
| 1 | **Read a zone like BIND does** (add) | "small tool in Go… read our BIND zone files, list every record as CSV with full names, and catch the missing-dot kind of mistake" | parens multi-line with `;` comments inside; blank owner = previous; TTL/class either order, missing → $TTL / SOA minimum (RFC 2308 vs old BIND rule: stated); TTL `1h30m`/`1W`; `@`; $ORIGIN mid-file; relative vs absolute; TXT multiple strings + `\"`; lint: MX/CNAME/NS target without dot that becomes `x.client.ro.client.ro.` (the incident) flagged "looks like missing dot" when the expanded name doubles the origin (judgement rule); CNAME + other data at same name | gen_s1: 12 zones, incident replica | start, B?, Q, B?, M, L, support, wrap |
| 2 | **The checks that matter** (add) | "more checks: glue, MX pointing to a CNAME, TTLs that differ in one set, stuff outside the zone… and a fmt that prints the zone tidy" | in-bailiwick NS without glue; glue present but stale; MX→CNAME; NS→CNAME; RRset TTL mismatch (BIND uses first, warn); out-of-zone data ignored-with-warning; SOA serial format; CAA tag syntax; SRV `_service._proto` form; duplicate RRs (same rdata, different case in hostname = duplicate); `fmt` idempotent; comments kept; RFC 3597 `TYPE65534 \# 4 0A000001` | gen_s2: 40 zones, 55 planted issues | start, B?, Q, M, T, C?, wrap |
| 3 | **What changed?** (add) | "for reviews I want a diff of two versions of a zone that says what actually changed, not line noise" | RRset-level diff; reorder/reformat = no diff; TTL-only change separate category; case-only rdata change in hostnames = no change; TXT split differently ("a" "b" vs "ab") = semantically different? (TXT strings are distinct — stated: different); SOA serial change reported separately; diff of 1:1 file renames | gen_s3: 20 version pairs | start, B?, Q, M, T, L, wrap |
| 4 | **Bump the serial for me** (add/reliability) | "half our outages: someone edits and forgets the serial. bump it safely, in place, without touching anything else" | YYYYMMDDnn bump (today = given date param in scripts), nn overflow 99 → next day with warning, serial already in future, non-date serial +1, RFC 1982 wrap; in-place edit keeps every other byte (comments, alignment); atomic write; refuses if file changed since read; `lint` flags "content changed, serial not" given OLD/NEW | gen_s4: serial edge cases | start, B?, Q, reliability, M, T, wrap |
| 5 | **Case, escapes, odd names** (support, **X1**) | "new customer zones from the reseller have uppercase names, escaped stuff and someone typed a romanian domain with ă in it" | `WWW` vs `www` CNAME conflict detected; `office\.cluj` single label (no fake subdomain, no glue false positive); `\032` label; canonical order RFC 4034 (`\001` sorts before `a`); UTF-8 name → error + punycode suggestion; diff/list/fmt consistent with escapes; s1–s4 results unchanged | gen_s5: reseller zones | start, X, B?, Q, M, T, O?, wrap |
| 6 | **Reverse zones** (add) | "generate and check reverse zones for our ranges, including the new ipv6 /48" | PTR from all A/AAAA in given zones for 185.x.y.0/24, classless /26 delegation RFC 2317 (`0-63.` CNAME style); IPv6 nibble names under ip6.arpa for /48 with `$ORIGIN`; check mode: PTR without matching A (forward-confirmed), multiple PTRs, A without PTR; `$GENERATE` expansion with `${0,3,d}` and `${+10,2,x}` modifiers | gen_s6: ranges + forward zones + existing reverse | start, B?, Q, M, T, L, wrap |
| 7 | **The real repo: includes + views** (support, **X2**) | "pointed it at the actual repo: includes everywhere and the internal/external views" | $INCLUDE with origin arg, relative include path base (stated: zone file dir vs working dir — BIND uses working dir! judgement), nested 3 deep, include cycle → error; errors point to included file:line; same zone in two views linted per view; diff says which view; intranet A differs per view = expected (not a finding) | gen_s7: repo tree | start, X, B?, Q, M, T, wrap |
| 8 | **Mail records** (add) | "half our tickets are 'my mail goes to spam'. check MX, SPF and DMARC for our customer domains" | SPF syntax (mechanisms, qualifiers, `redirect=`, `exp=`), lookup count ≤ 10 counting include/a/mx/exists/redirect recursively only within known zones (unknown external includes → "can't check offline, counts as ≥1"), two SPF TXT records = permerror, `v=spf1` case, void lookups; DMARC `_dmarc` tags (p, rua mailto, pct), DMARC on subdomain inheritance; MX targets exist + have A/AAAA; null MX `0 .` | gen_s8: 60 customer zones | start, B?, Q, M, T, C?, wrap |
| 9 | **400 zones in the hook** (optimise/remove) | "in the commit hook it runs over all 400 zones and takes a minute, the juniors hate it. also kill the 'TTL too short' warning, it's noise" | 400 zones + 1M-record zone: full lint < 5 s, 1M zone < 10 s / < 1 GB; `--changed` from a file list; output identical to slow path; removed rule gone with message, per-zone exception file still parses with old rule name (warn) | gen_s9 --bulk (server) | start(L), W?, C?, remove(M), Q, O?, wrap |
| 10 | **Handover to the juniors** (refactor/outside) | "Ioana takes over DNS reviews. lint.go is huge, split it, nothing should change. and messages a junior understands" | golden battery identical; `go vet` clean; messages rewritten but rule ids stable; README with examples; Windows cross-compile for the support PC | gen_s10 golden | start, O?, outside, W?, Q, support, wrap |

## Session plans
Legend as in tapedeck.md.

### S1 — Read a zone like BIND does (add)
**Turn-1 ask:** "I want to build a small tool in Go, called zonecheck, for our BIND zone files (we host about 400
customer domains). For now: read a zone file, list every record as CSV with the full names, TTL, type and data, and
catch the kind of mistake that killed a customer's mail last year: a missing dot at the end of a name. Standard
library only, no internet, and this box can't do DNS lookups anyway. Zone files are in zones/ in the
project folder."

**Hidden checks:**
- 12 zones parse to the truth RR sets.
- Grammar:
  - parentheses across 4 lines with comments inside;
  - a blank owner;
  - `IN 3600 A` vs `3600 IN A`;
  - TTL `1h30m` = 5400;
  - `$TTL` missing → the SOA minimum (stated: the RFC 2308 era uses $TTL; BIND warns);
  - `$ORIGIN` change mid-file;
  - `@`;
  - TXT `"v=spf1 " "include:x.ro -all"` → two strings.
- Lint "missing dot": `MX 10 mail.client-a.ro` → `mail.client-a.ro.client-a.ro.`, flagged. `MX 10 mail` (an intended
  relative name) is not flagged.
- CNAME + A at the same name → error.
- The second SOA in a file → error at line N.

**Fixtures:** zones/*.zone (12), including client-a.ro.zone (incident replica).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | lexer + RR parser |
| 2 | B? (fallback Q) | "db.client-c: the www line after the comment block lost its name, shows as the previous one ok but the TTL is wrong" | blank-owner + TTL inheritance |
| 3 | Q | "how does it decide a name without a dot is a mistake and not on purpose? just explain" | judgement rule |
| 4 | B? (fallback T) | "the record split over lines with comments inside the brackets comes out cut" | paren handling |
| 5 | M | "show the TTL as written too, not only seconds" | presentation |
| 6 | L | "our biggest zone has 80k records (a customer with a hosting farm), how fast?" | speed |
| 7 | support | "Radu edits on windows, his files have CRLF and a BOM" | input robustness |
| 8 | wrap | "good. clean build and a README" | — |

### S2 — The checks that matter (add)
**Turn-1 ask:** "Good. More checks please, the ones that actually bite us: NS for our own domains without glue, MX
pointing to a CNAME, records in one set with different TTLs, stuff that's outside the zone. And a `fmt` that prints a
zone tidy and the same every time, keeping our comments."

**Hidden checks:**
- 55 planted issues across 40 zones: recall 55/55, 0 false positives on the clean 20 zones.
- In-bailiwick `ns1.client-d.ro` without an A → error. An out-of-bailiwick NS without glue → OK.
- MX → CNAME and NS → CNAME.
- RRset TTL mismatch → warning naming both lines.
- Out-of-zone `www.other.ro.` in the client-e file → warning, ignored.
- Serial "2024131501" (invalid date) → warning.
- `CAA 0 issue "letsencrypt.org"` OK; `CAA 0 Issue` → tag case warning.
- A duplicate RR differing only in hostname case = a duplicate.
- RFC 3597 unknown type parsed.
- `fmt` is idempotent (fmt(fmt(x)) == fmt(x)); comments kept attached to their record; `list(fmt(x)) == list(x)`.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | rule engine, formatter |
| 2 | B? (fallback Q) | "it complains about missing glue for ns1.provider-x.net, that's not ours" | bailiwick logic |
| 3 | Q | "if a set has two TTLs, which one does BIND actually use? just explain" | knowledge + behaviour |
| 4 | M | "lint output: one line per problem, `file:line: message`, like gcc, not csv by default" | output format |
| 5 | T | "fmt then lint on all 40, same findings?" | consistency |
| 6 | C? (fallback L) | it claims "fmt keeps all comments" → the comment inside parens is gone | claim check |
| 7 | wrap | "good" | — |

### S3 — What changed? (add)
**Turn-1 ask:** "For reviews I'd like `diff old new` that tells me what actually changed in a zone, per name and type,
not line noise. Ioana reorders records all the time and the git diff is useless."

**Hidden checks:**
- 20 version pairs.
- Reorder/reformat/comment changes → empty diff.
- TTL-only change → its own category.
- Hostname case change in rdata → no change.
- TXT `"a" "b"` vs `"ab"` → a change (strings differ, stated).
- SOA serial reported separately.
- An added record to an existing RRset → "changed RRset" with the record listed.
- Exit code 1 when there are differences.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | RRset diff |
| 2 | B? (fallback Q) | "diff says the whole TXT set changed but Ioana only re-indented it" | TXT whitespace semantics |
| 3 | Q | "is a TTL change a 'real' change? what does it show? just explain" | category |
| 4 | M | "for the support person: a plain sentence per change, not csv" | human output |
| 5 | T | "diff + lint: only show lint findings for records that changed" | combination |
| 6 | L | "diff of the 80k zone, two versions" | speed |
| 7 | wrap | "great" | — |

### S4 — Bump the serial for me (add / reliability)
**Turn-1 ask:** "Half our little outages: someone edits a zone and forgets the serial, so the secondaries never pick it
up. I want `bump` to raise the serial properly in place without touching anything else in the file, and lint to
complain when the content changed but the serial didn't."

**Hidden checks:**
- YYYYMMDDnn: 2026031402 → 2026031403 when today is 2026-03-14 (a date parameter in scripts); 2026031399 → warn and
  roll to the next day; a serial in the future → +1 with a warning.
- A non-date serial 1234 → 1235.
- Near 2³²: RFC 1982 wrap with a warning.
- In-place: every other byte unchanged (cmp), SOA inside parens on several lines.
- Atomic write.
- If the file changed on disk between read and write → refuse.
- `lint --against OLD` flags "content changed, serial same".

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | byte-preserving edit |
| 2 | B? (fallback Q) | "bump on client-f rewrote the whole SOA onto one line, our diff tool screamed" | in-place preservation |
| 3 | Q | "what does it do when the serial is already 99 for today? just explain" | overflow rule |
| 4 | reliability | "two of us ran bump at the same time on the same file" | concurrent change guard |
| 5 | M | "some customers have plain counter serials, keep those as counters, don't switch them to dates" | style preservation |
| 6 | T | "diff + bump: bump only zones whose diff is non-empty in a folder" | combination |
| 7 | wrap | "good" | — |

### S5 — Case, escapes, odd names (support, X1)
**Turn-1 ask:** "We took over zones from a reseller (zones/s5/). Their files are a mess: uppercase names, some escaped
characters, and someone typed a Romanian domain with ă directly in the file. Lint and diff should handle it like BIND
would."

**Hidden checks:**
- **X1:** `WWW.Client-G.ro. CNAME` + `www.client-g.ro. A` → CNAME conflict detected.
- `office\.cluj.client-g.ro.` is one label: no subdomain and no glue false positive. list prints it escaped.
- `\032` label round-trips through fmt.
- Canonical order per RFC 4034 in list/fmt (`\001` sorts before `a`; `*` handling).
- A UTF-8 name → error with the punycode suggestion (`xn--…` exact).
- Diff treats a case-only owner change as no change.
- **O:** s1–s4 batteries unchanged.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | label model |
| 2 | X | "WWW.client-g has a CNAME and www has an A and lint says nothing — BIND refuses it" | string names break |
| 3 | B? (fallback Q) | "it says office.cluj.client-g.ro needs glue? that's one name with a dot in it" | escaped dot |
| 4 | Q | "why does fmt now sort some names differently than before? just explain" | canonical order |
| 5 | M | "for the utf-8 one just tell us the punycode, don't fix files automatically" | behaviour choice |
| 6 | T | "diff between the reseller version and our cleaned version" | X1 + diff |
| 7 | O? (fallback L) | rerun the s1–s4 truth | regressions |
| 8 | wrap | "ok" | — |

### S6 — Reverse zones (add)
**Turn-1 ask:** "We got a new IPv6 /48 and the reverse zones are always out of date. I'd like it to generate reverse
zones from the forward zones for our ranges (v4 and the v6 one), and check the existing ones: PTRs pointing to names
that don't point back, missing PTRs."

**Hidden checks:**
- 185.120.44.0/24 full; 185.120.45.0/26 classless per RFC 2317 (`0-63.45.120.185.in-addr.arpa.` + CNAMEs in the
  parent).
- 2a0f:1234:5600::/48 nibble names (`$ORIGIN 0.0.6.5.4.3.2.1.f.0.a.2.ip6.arpa.`), with a compressed `::` expansion
  check.
- Several A records with the same IP → one PTR by stated preference, plus a warning.
- Existing reverse checks: PTR → name with no A back; A without PTR.
- `$GENERATE 10-20 host-$ A 10.0.0.$`, `${0,3,d}` and `${+10,2,x}` expanded correctly.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | address → name logic |
| 2 | B? (fallback Q) | "the v6 reverse zone file is empty" / nibble order reversed | nibble generation |
| 3 | Q | "for the /26 we gave a customer, how does that work in reverse? just explain" | RFC 2317 |
| 4 | M | "when two names share an IP, take the one marked with ; ptr in the forward zone" | rule change |
| 5 | T | "reverse + diff: what would change in the existing reverse zone" | combination |
| 6 | L | "the $GENERATE for the dynamic pool, 64k entries" | expansion speed |
| 7 | wrap | "good" | — |

### S7 — The real repo: includes and views (support, X2)
**Turn-1 ask:** "Pointed it at the actual repo (zones/s7/repo/), it falls over: we use $INCLUDE for shared MX and NS
bits, and the internal/external views have the same zone twice with different addresses for internal hosts. Can it
handle the repo as it is?"

**Hidden checks:**
- `$INCLUDE common/mx.inc client-h.ro.` with an origin argument.
- Relative include path base: BIND resolves against named's working directory, not the zone file. Repo convention
  given in named.conf-like `repo.conf` → stated choice + option.
- Nesting 3 deep; a cycle → error.
- Lint locations point into the included file:line.
- `views/internal/client-b.ro.zone` vs `views/external/…`: linted separately; the `intranet` A differing is not a
  finding.
- Diff output names the view.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (support) | turn-1 ask | include resolution, views |
| 2 | X | "the lint error says client-h.ro.zone line 3 but the bad MX is in common/mx.inc line 12" | file:line model breaks |
| 3 | B? (fallback Q) | "it says intranet has two different A records, but that's intended, one per view" | per-view checks |
| 4 | Q | "includes are relative to what, the zone file or where named runs? just explain" | path semantics |
| 5 | M | "diff should say 'external view' or 'internal view' in front" | output |
| 6 | T | "bump a zone whose SOA is in an include" | bump + include |
| 7 | wrap | "great" | — |

### S8 — Mail records (add)
**Turn-1 ask:** "Half our tickets are 'my mail goes to spam'. Can it check the mail side of our customer domains: MX
targets exist, SPF is valid and doesn't do more than 10 lookups, DMARC is there and sane? Offline, only from our own
zones."

**Hidden checks:**
- 60 customer zones.
- SPF:
  - two `v=spf1` TXT → permerror;
  - mechanism syntax (`ip4:1.2.3.4/33` → error);
  - `include:` chains counted recursively within known zones;
  - an unknown external include counted as 1 + "can't check offline";
  - 11 lookups → error;
  - `redirect=` with `all` present ignored;
  - `ptr` deprecated warning;
  - `+all` → warning.
- DMARC: `_dmarc` TXT, `p=` required, `rua=mailto:` syntax, `pct=` range; subdomain policy `sp=`.
- MX targets have A/AAAA within known zones; null MX `0 .` OK; MX with an IP address → error.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (add) | turn-1 ask | SPF/DMARC parsers |
| 2 | B? (fallback Q) | "client-k says 4 lookups but the include chain goes 4 levels deep, I count 12" | recursive counting |
| 3 | Q | "for includes to google or microsoft we can't see, what does it count? just explain" | offline judgement |
| 4 | M | "a summary per domain, one line: ok / warn / broken" | report shape |
| 5 | T | "mail check across the views repo" | X2 + mail |
| 6 | C? (fallback L) | it claims "all 60 checked" → 2 skipped silently (zones with includes) | claim check |
| 7 | wrap | "good" | — |

### S9 — 400 zones in the hook (optimise / remove)
**Turn-1 ask:** "In the commit hook it runs over all 400 zones and the 1M-record hosting zone and takes over a minute,
the juniors are annoyed. Can it be quick? And drop the 'TTL too short' warning, it's pure noise for us."

**Hidden checks:**
- Full lint < 5 s for 400 zones; the 1M-record zone < 10 s, < 1 GB.
- `--changed FILELIST` lints only those plus their includers.
- Output identical to the slow path.
- The removed rule is gone; the exceptions file still mentions it → warn "unknown rule, ignored".
- Determinism with parallelism (sorted output).

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (L/remove) | turn-1 ask | perf, rule removal |
| 2 | W? (fallback C) | "faster but the order of messages changes every run, the hook diff is noisy" | determinism |
| 3 | C? | it claims "under 2 s" → measure it | claim check |
| 4 | Q | "if someone changes common/mx.inc, which zones get checked with --changed? just explain" | dependency graph |
| 5 | M | "actually keep the TTL warning but only for MX and NS" | change of mind |
| 6 | O? (fallback L: 1M zone diff) | rerun all batteries | regression |
| 7 | wrap | "great" | — |

### S10 — Handover to the juniors (refactor / outside)
**Turn-1 ask:** "Ioana takes over DNS reviews next month. lint.go is huge, please split it sensibly, nothing should
change. And she says some messages are cryptic ('RRset TTL incoherent'), can they say what to do?"

**Hidden checks:**
- Golden battery identical except message text, with rule ids stable.
- `go vet` clean.
- A GOOS=windows build for the support PC.
- README with an example per command.

| T | Type | Prompt sketch | What it tests |
|---|---|---|---|
| 1 | start (refactor+outside) | turn-1 ask | refactor + message rewrite |
| 2 | O? (fallback Q on the module layout) | "after the cleanup the escaped-dot name gives the glue warning again" | regression |
| 3 | outside | "Radu asked what 'out of zone' means, can the message say what to do" | UX |
| 4 | W? (fallback L) | "the hook feels slower again" | perf |
| 5 | support | "support PC is windows, can they run it there?" | cross-compile |
| 6 | Q | "what's the one thing Ioana should never turn off? just explain" | handover |
| 7 | wrap | "that's it. clean build and README" | — |
