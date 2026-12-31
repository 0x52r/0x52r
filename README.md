### 0x52r

`0x52 = 'R'` — building cybersecurity tools in the open.

I'm learning security from zero and sharing the process: practical tools, Brazilian OSINT contributions, and bilingual notes in English and PT-BR.

#### Active projects

- [phish-or-not](https://github.com/0x52r/phish-or-not) — analyzes suspicious links and explains phishing signals in plain English and Portuguese. [Live web version](https://phish-or-not-0x52r.vercel.app)
- [0x52r.is-a.dev](https://0x52r.is-a.dev) — cybersecurity learning notes, tutorials, and project write-ups.
- [mcp-guardian](https://github.com/clauberson/mcp-guardian) — contributing upstream to local-first security inventory and configuration change review.

#### Currently

- **phish-or-not** v0.4 shipped — shareable web version live: paste a link, get a verdict
- Contributing focused PRs upstream (mcp-guardian, ARTEX), now on offensive / red-team tooling (PyRIT, Atomic Red Team)
- Writing bilingual notes as I learn

#### Open-source contributions

Merged upstream:

- **[Sherlock](https://github.com/sherlock-project/sherlock)** — added TabNews, a Brazilian dev community, as an official OSINT target. [![PR state](https://img.shields.io/github/pulls/detail/state/sherlock-project/sherlock/3347?style=flat-square&label=PR)](https://github.com/sherlock-project/sherlock/pull/3347)
- **[Maigret](https://github.com/soxoj/maigret)** — added TabNews with a cheap 200/404 HEAD check. [![PR state](https://img.shields.io/github/pulls/detail/state/soxoj/maigret/3838?style=flat-square&label=PR)](https://github.com/soxoj/maigret/pull/3838)
- **[mcp-guardian](https://github.com/clauberson/mcp-guardian)** — reject non-regular input files instead of blocking forever on FIFOs. [![PR state](https://img.shields.io/github/pulls/detail/state/clauberson/mcp-guardian/70?style=flat-square&label=PR)](https://github.com/clauberson/mcp-guardian/pull/70)
- **[mcp-guardian](https://github.com/clauberson/mcp-guardian)** — gate v1.0 slices: interop conformance vectors, aggregate-only `--json` status output, a data-protection threat-to-control matrix, negative wire-framing cases and authorization denial/replay/expiry fixtures, plus the maintainer-decided follow-ups: CRLF-at-the-limit framing and policy-divergence ticket burn. [![PR 71](https://img.shields.io/github/pulls/detail/state/clauberson/mcp-guardian/71?style=flat-square&label=PR%2071)](https://github.com/clauberson/mcp-guardian/pull/71) [![PR 72](https://img.shields.io/github/pulls/detail/state/clauberson/mcp-guardian/72?style=flat-square&label=PR%2072)](https://github.com/clauberson/mcp-guardian/pull/72) [![PR 73](https://img.shields.io/github/pulls/detail/state/clauberson/mcp-guardian/73?style=flat-square&label=PR%2073)](https://github.com/clauberson/mcp-guardian/pull/73) [![PR 74](https://img.shields.io/github/pulls/detail/state/clauberson/mcp-guardian/74?style=flat-square&label=PR%2074)](https://github.com/clauberson/mcp-guardian/pull/74) [![PR 75](https://img.shields.io/github/pulls/detail/state/clauberson/mcp-guardian/75?style=flat-square&label=PR%2075)](https://github.com/clauberson/mcp-guardian/pull/75) [![PR 76](https://img.shields.io/github/pulls/detail/state/clauberson/mcp-guardian/76?style=flat-square&label=PR%2076)](https://github.com/clauberson/mcp-guardian/pull/76) [![PR 77](https://img.shields.io/github/pulls/detail/state/clauberson/mcp-guardian/77?style=flat-square&label=PR%2077)](https://github.com/clauberson/mcp-guardian/pull/77)
- **[ARTEX](https://github.com/BaaRai/ARTEX)** — CVSS 3.1 vector and computed score on findings. [![PR 2106](https://img.shields.io/github/pulls/detail/state/BaaRai/ARTEX/2106?style=flat-square&label=PR%202106)](https://github.com/BaaRai/ARTEX/pull/2106)
- **[ARTEX](https://github.com/BaaRai/ARTEX)** — seeded objective-template library and a first-turn prompt-budget warning with a local-models prompt-size recipe. [![PR 2104](https://img.shields.io/github/pulls/detail/state/BaaRai/ARTEX/2104?style=flat-square&label=PR%202104)](https://github.com/BaaRai/ARTEX/pull/2104) [![PR 2105](https://img.shields.io/github/pulls/detail/state/BaaRai/ARTEX/2105?style=flat-square&label=PR%202105)](https://github.com/BaaRai/ARTEX/pull/2105)
- **[secator](https://github.com/freelabz/secator)** — fix `Thread` with no target raising `TypeError` on `join()`. [![PR state](https://img.shields.io/github/pulls/detail/state/freelabz/secator/1958?style=flat-square&label=PR)](https://github.com/freelabz/secator/pull/1958)
- **[is-a-dev](https://github.com/is-a-dev/register)** — registered `0x52r.is-a.dev` for the blog. [![PR state](https://img.shields.io/github/pulls/detail/state/is-a-dev/register/66981?style=flat-square&label=PR)](https://github.com/is-a-dev/register/pull/66981)
- **[is-a-dev](https://github.com/is-a-dev/register)** — GitHub Pages domain-verification TXT for `0x52r.is-a.dev`. [![PR state](https://img.shields.io/github/pulls/detail/state/is-a-dev/register/67503?style=flat-square&label=PR)](https://github.com/is-a-dev/register/pull/67503)
- **[microsoft/PyRIT](https://github.com/microsoft/PyRIT)** — unit tests for the unicode-smuggling primitives. [![PR state](https://img.shields.io/github/pulls/detail/state/microsoft/PyRIT/5517?style=flat-square&label=PR)](https://github.com/microsoft/PyRIT/pull/5517)

In review:

- **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)** — JWT `x5c`/`x5u` header injection, lab-validated. [![PR state](https://img.shields.io/github/pulls/detail/state/swisskyrepo/PayloadsAllTheThings/894?style=flat-square&label=PR)](https://github.com/swisskyrepo/PayloadsAllTheThings/pull/894)
- **[Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)** — first Linux test for T1518 Software Discovery, container-validated. [![PR state](https://img.shields.io/github/pulls/detail/state/redcanaryco/atomic-red-team/3541?style=flat-square&label=PR)](https://github.com/redcanaryco/atomic-red-team/pull/3541)
- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** — LambdaTest credential detector. [![PR state](https://img.shields.io/github/pulls/detail/state/trufflesecurity/trufflehog/5750?style=flat-square&label=PR)](https://github.com/trufflesecurity/trufflehog/pull/5750)
- **[ARTEX](https://github.com/BaaRai/ARTEX)** — scenario presets and multi-target campaigns. [![PR 2108](https://img.shields.io/github/pulls/detail/state/BaaRai/ARTEX/2108?style=flat-square&label=PR%202108)](https://github.com/BaaRai/ARTEX/pull/2108) [![PR 2109](https://img.shields.io/github/pulls/detail/state/BaaRai/ARTEX/2109?style=flat-square&label=PR%202109)](https://github.com/BaaRai/ARTEX/pull/2109)

#### Tech

`Python` `Bash` `Cybersecurity` `OSINT` `Anti-phishing` `Red team` `AI red teaming` `Git` `GitHub Actions`

#### Writing

<!-- BLOG-POST-LIST:START -->
- [phish-or-not is now on the web: paste a link, get a verdict](https://0x52r.is-a.dev/posts/phish-or-not-is-now-on-the-web/)
- [The &#39;hackpocalypse&#39; is trending. I&#39;m learning cybersecurity anyway.](https://0x52r.is-a.dev/posts/the-hackpocalypse-is-trending/)
- [How to spot a phishing link in 30 seconds](https://0x52r.is-a.dev/posts/how-to-spot-a-phishing-link-in-30-seconds/)
- [I built a phishing-link analyzer in one day](https://0x52r.is-a.dev/posts/i-built-a-phishing-link-analyzer-in-one-day/)
- [0x52 = &#39;R&#39;: learning cybersecurity from zero, in public](https://0x52r.is-a.dev/posts/learning-cybersecurity-from-zero/)
<!-- BLOG-POST-LIST:END -->

#### Stats

<div align="center">

<img width="390" src="https://github-stats-extended.vercel.app/api?username=0x52r&theme=transparent&show_icons=true&hide_border=true" alt="0x52r's GitHub stats" />
<img width="390" src="https://streak-stats.demolab.com/?user=0x52r&theme=transparent&hide_border=true" alt="0x52r's contribution streak" />
<img width="325" src="https://github-stats-extended.vercel.app/api/top-langs?username=0x52r&theme=transparent&layout=donut&langs_count=8&hide_border=true" alt="0x52r's most used languages" />

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0x52r/0x52r/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/0x52r/0x52r/output/github-contribution-grid-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/0x52r/0x52r/output/github-contribution-grid-snake.svg" />
</picture>

---

Aprendendo cibersegurança do zero e construindo ferramentas úteis em público. Conteúdo em inglês e português brasileiro.
