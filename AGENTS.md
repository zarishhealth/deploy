# AGENTS.md — deploy

**Scope:** this repository. The workspace rules are in
`/home/healthbgd/zarishhealth/GOVERNANCE.md`; where the two disagree, the stricter
rule wins. `CATALOGUE.md` §3.10 has the layout, `BLUEPRINT.md` §14 the data rules.

## Verify

```sh
scripts/check.sh             # shell, hadolint, naming, reuse, gitleaks
scripts/check.sh shell       # only the named check
```

No workflow is committed. The image build itself is **not run** here: it needs Docker
and a `core` checkout. Say so in a report rather than claiming it passed.

## Cautions

- **No secrets in this repository, ever** — the most common way a deployment repository
  is compromised. No token, no password, no key, no Cloudflare tunnel token, no
  `site.toml` with real values. A secret found in a file or a commit is a **stop
  condition**: report the file and line (never the value) and wait.
- **No real hostnames except the decided runtime API origin.** That origin is
  `https://api.zarish.org` (`D-01`, ADR 0002 in `docs`); everything else stays a
  placeholder and Cloudflare files are `*.example` only.
- **Base images are pinned by digest.** Never replace a digest with a moving tag for
  convenience.
- The image must not contain a JVM. Do not add a build step that installs one
  (rule 14).
- Nothing in `monitoring/` or `infra/` may send real patient data anywhere; a metric
  label is not a place for an identifier.
