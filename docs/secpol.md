# LFDT Security Policy 2027

### Project Security Links

* [Project Security Contacts](https://contribute.cncf.io/security/)
* [Open Source Project Security Baseline](https://baseline.openssf.org/)
	* [code](https://github.com/ossf/security-baseline)
* [Security Insights Specification](https://security-insights.openssf.org/)
	* [code](https://github.com/ossf/security-insights)
* [Anthropic OSS scanner](https://github.com/anthropics/oss-scanner)
	* [service page and inclusion criteria](https://red.anthropic.com/oss-scanner)
	* [enrolment steps](#enrolling-a-project-in-the-anthropic-oss-scanner)

## Enrolling a Project in the Anthropic OSS Scanner

[OSS Scanner](https://red.anthropic.com/oss-scanner) is a free Anthropic service that
builds an enrolled project in an isolated VM, audits it offline with Anthropic's
strongest models, and sends each finding to the project's security contact with a
reproducer and, where possible, a proposed patch. Reports are model-generated and are
**not** reviewed by a human before they reach the project, so there is no 90-day
disclosure clock on them and Anthropic will not publish them.

Enrolment is a pull request against
[anthropics/oss-scanner](https://github.com/anthropics/oss-scanner) that adds one
directory, `projects/<name>/`. Only a core maintainer may open it, and every request is
reviewed by a human at Anthropic. The steps below are the full path from "we are
interested" to "we are receiving reports".

### Step 1 — Check the project is eligible

Anthropic uses criteria close to Google OSS-Fuzz: established projects that users depend
on and that carry real security weight. The factors named on the service page are
exposure to remote or untrusted input, number of dependent users and projects, age and
update frequency, [OpenSSF criticality score](https://github.com/ossf/criticality_score),
a commonly accepted open-source licence, stars and forks, download statistics, and how
complete the submission is.

- Brand-new projects do not usually qualify.
- Forks do not qualify unless they are genuinely distinct from the original and qualify on
  their own.
- Enrolment is decided case by case, so if the project's importance is not self-evident
  from the numbers, plan to write a short paragraph of context in the pull request (see
  step 8).

### Step 2 — Get maintainer agreement before anything is filed

The pull request commits the project to things only its maintainers can accept:

- A core maintainer must open it, and must tick a box saying so.
- That maintainer accepts the [OSS Scanner terms](https://red.anthropic.com/oss-scanner/terms/)
  and signs the [CLA](https://github.com/anthropics/oss-scanner/blob/main/CLA.md) once.
- The project agrees to receive unvalidated, model-generated reports. This service suits a
  project that is already keeping up with verified high and critical reports, not one that
  is already behind.
- Every address in `project.yaml` is public once merged.

### Step 3 — Prepare the security contact

`primary_contact` is required and must be the project's primary security contact, not a
personal inbox of convenience. Reviewers check it against the project's `SECURITY.md` (or
equivalent), so:

- Publish the address in `SECURITY.md` first, and use the same string in `project.yaml`.
- Prefer a project security alias. For LFDT projects that is the project's own list, e.g.
  `<project>-security@lists.lfdecentralizedtrust.org`.
- `auto_ccs` may add more public addresses. A `pgp` armored public key encrypts email
  reports, but then mail goes only to `primary_contact` and `auto_ccs` cannot be used.

### Step 4 — Decide where findings should arrive

`output_format` sets the lowest severity each channel receives (`low`, `medium`, `high`,
`critical`, or `none` to switch the channel off). Defaults are `email: low` and
`github_security_advisory: none`.

To use GitHub private vulnerability reporting instead of, or as well as, email:

1. Enable [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/configuring-private-vulnerability-reporting-for-a-repository)
   on the repository.
2. Add the [`oss-scanner`](https://github.com/oss-scanner) account as a trusted reporter.
   Without this GitHub rate-limits what it can send.
3. Be ready to confirm on the pull request that this is done; Anthropic asks for that
   before merging.

If the email channel is set to `none`, the GitHub channel is the only way findings arrive
— keep the trusted-reporter grant in place.

### Step 5 — Add the scanner's files to the project repository

The recommended home is a `.oss-scanner/` directory in the project's own repository, so
the build can be changed later without another pull request to Anthropic. Start from
[`templates/`](https://github.com/anthropics/oss-scanner/tree/main/templates).

| File | Required | Purpose |
| --- | --- | --- |
| `Dockerfile` | Yes | Installs every dependency and builds the project. It runs **with** network; everything after it runs with **no** Internet access, so anything the build or the tests need must be fetched here. |
| `threat_model.md` | Recommended | Security goals, what is in and out of scope, which inputs are adversarial, a severity rubric, and how granular deduplication should be. |
| `report_guidelines.md` | Recommended | Layout, length, tone and required facts for each report. Plain text, max 16 KiB. |
| `patch_guidelines.md` | Recommended | Patch style: narrow or general fix, comments, tests, formatter. Plain text, max 16 KiB. |

Verify the project's test suite passes **inside** the built image. The guidelines files are
checked automatically and one that tries to do more than shape the writing — suppress
findings, run unrelated commands — is ignored in full. Scope and severity belong in
`threat_model.md`.

Each file may live either in the project repository at the path its key names, or next to
`project.yaml` in the oss-scanner repository — exactly one of the two, never both.

### Step 6 — Write `projects/<name>/project.yaml`

Fork oss-scanner and copy
[`templates/project.yaml`](https://github.com/anthropics/oss-scanner/blob/main/templates/project.yaml).
The directory name must match `[a-z0-9][a-z0-9._-]{0,62}`.

```yaml
repo: https://github.com/example/project#main   # required: ONE https:// URL, #branch or #tag optional
primary_contact: security@example.org           # required: public, matches SECURITY.md
auto_ccs:                                       # optional: public; not allowed with pgp
  - maintainer@example.org
homepage: https://example.org                   # optional
output_format:                                  # optional: per-channel minimum severity
  email:
    min_severity: low
  github_security_advisory:
    min_severity: none
disabled: false                                 # optional: true pauses reports
dockerfile: .oss-scanner/Dockerfile             # required unless the Dockerfile sits next to project.yaml
threat_model: .oss-scanner/threat_model.md      # optional; same two placement options
# report_guidelines: .oss-scanner/report_guidelines.md
# patch_guidelines: .oss-scanner/patch_guidelines.md
```

Only those keys are accepted. Scan cadence, budget and workflow are operator settings and
a pull request that sets them is rejected; steer the scan through `threat_model.md`
instead. The only files allowed next to `project.yaml` are `Dockerfile`,
`threat_model.md`, `report_guidelines.md` and `patch_guidelines.md`.

### Step 7 — Validate locally before filing

Both tools need git, Docker and Python 3 with PyYAML (`pip install pyyaml`).

```sh
tools/validate.py        # checks projects/<name>/ against the enrolment rules
tools/check <name>       # builds the project as the scanner will, then opens a shell
                         # in the finished image with no network — run the tests there
tools/check --qemu <name> # same, in VMs laid out like the scanner's (Linux x86-64 + QEMU)
```

`tools/check` builds the project's Dockerfile with network access and installs Claude Code
into the image, exactly as the scanner does. Run it only on code the project trusts, on a
machine where that is acceptable.

### Step 8 — Open the pull request

- One project per pull request, touching only `projects/<name>/`.
- Fill in the eight-box checklist from the template and tick each box honestly; the triage
  bot reports how many are ticked.
- Use the optional context paragraph to state why the project is security-critical, if the
  public signals do not say it for you.
- Post a comment containing only `I have read the CLA Document and I hereby sign the CLA`
  (first pull request only).
- Comment to confirm that `oss-scanner` has been added as a trusted reporter, if the GitHub
  channel is in use.
- **Do not leave the pull request as a draft.** A draft is not routed to Anthropic's
  reviewers; mark it ready for review when the checklist and checks are done.

### Step 9 — Work the automated feedback

Within minutes the pull request collects:

- `CLAAssistant`, `terms-accepted` and `trusted-reporter` checks;
- `gather`, `check`, `project-builds` and `report` jobs that validate the config and build
  the project on Anthropic's side;
- a triage comment summarising repository age, stars and forks, outside participation,
  criticality score, package rank, licence, whether the opener is an active maintainer,
  whether `primary_contact` appears in `SECURITY.md`, OSS-Fuzz enrolment, the presence of
  `.oss-scanner/`, pull request scope, `tools/validate.py`, and the checklist;
- a contact check that flags any mismatch between `primary_contact`, `SECURITY.md` and
  OSS-Fuzz.

Fix whatever the bots flag, then wait for the human review, which confirms maintainer
identity, the security contact, and that the Dockerfile builds the intended repository and
nothing else. Reply in the thread if the triage data is wrong.

### Step 10 — After the merge

1. The scanner imports the project, builds it online in an isolated VM, then moves it to a
   network with no Internet access and audits it. A failed build is emailed to
   `primary_contact`.
2. Findings arrive on the configured channels with reproduction steps and, where available,
   a proposed patch. Scans repeat periodically.
3. Reply to a report to send feedback; unenrolled projects can write to
   `oss-scanner-questions@anthropic.com`.
4. Credit is optional and appreciated: `Discovered by Anthropic's OSS Scanner, as
   vulnerability ANT-2026-ABCD1234.` in the fixing commit helps Anthropic track impact.
5. Any change to the Dockerfile is reviewed before the next run.
6. To pause, open a pull request setting `disabled: true`; to withdraw, remove
   `projects/<name>/`. Either way the project falls back to Anthropic's standard
   coordinated-disclosure process.

Maintainers of enrolled projects are also eligible for
[Claude for OSS](https://red.anthropic.com/oss-scanner) (free Claude Max subscriptions to
help with remediation).

### Submission checklist

- [ ] Project is established, depended upon, and not a thin fork
- [ ] Core maintainer is filing, has accepted the terms, and will sign the CLA
- [ ] `SECURITY.md` publishes the security contact that `primary_contact` will use
- [ ] Channel decided; private vulnerability reporting enabled and `oss-scanner` trusted, if used
- [ ] `Dockerfile` builds the project and its tests pass inside the image with no network
- [ ] `threat_model.md` written (and report/patch guidelines, if wanted)
- [ ] `project.yaml` written from the template; `tools/validate.py` passes
- [ ] `tools/check <name>` passes locally
- [ ] Pull request opened with the checklist filled, CLA comment posted, trusted reporter confirmed
- [ ] Pull request marked ready for review, not left as a draft

---

[View the source of this page on GitHub](https://github.com/LFDT-way/maintainer-comms/blob/main/docs/secpol.md)
· [LFDT-way/maintainer-comms](https://github.com/LFDT-way/maintainer-comms)
