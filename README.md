# ElastAlert2 Rule Validator: GitLab CI template

[![Test template](https://github.com/kingchun1991/elastalert2-rule-validator-gitlab-ci/actions/workflows/test-template.yml/badge.svg)](https://github.com/kingchun1991/elastalert2-rule-validator-gitlab-ci/actions/workflows/test-template.yml)

This GitLab CI template validates [ElastAlert2](https://github.com/jertel/elastalert2)
rules **offline**, inside the ElastAlert2 image you run in production. It never
connects to Elasticsearch or OpenSearch and never sends an alert. Each rule is
checked, run against sample logs when you provide them, and reported as
**ERROR / WARN / PASS**. Any ERROR fails the job, and so does a run that
produces no report.

GitLab jobs usually have network access, so the validator does not rely on the
network being off: every ElastAlert process it starts blocks socket connections
and host name lookups itself, and `new_term` rules load no term history. A rule
or `config.yaml` that names a production cluster is never queried. It needs a
runner that can start the ElastAlert2 image (Docker or Kubernetes executor).

It runs the same validator as the GitHub Action
[elastalert2-rule-validator-action](https://github.com/kingchun1991/elastalert2-rule-validator-action).
That page documents the checks, test data, expect formats and reports in full.

## Quick start

```yaml
# .gitlab-ci.yml
include:
  - remote: "https://raw.githubusercontent.com/kingchun1991/elastalert2-rule-validator-gitlab-ci/v1.0.3/templates/elastalert2-rule-validator.yml"

variables:
  ELASTALERT2_IMAGE: "jertel/elastalert2:2.31.0"   # the version you run
```

The job `elastalert2-rule-validator` runs in the `test` stage on tags, merge
requests, the default branch and **Run pipeline**. If your `.gitlab-ci.yml`
has its own `stages:` list without `test`, GitLab rejects the pipeline
(`chosen stage test does not exist`): set the job's stage, see
[Change the job](#change-the-job). Results appear in:
* the merge request widget (**Tests**);
* the pipeline **Tests** tab (JUnit);
* the job artifacts: `validation-report.html`, which is searchable, plus CSV,
  Markdown and JSON.

## Repository layout

```
rules/<rule>.yml
validate/<rule>/sample/<case>.json   # sample logs: raw OpenSearch/Elasticsearch export, array or NDJSON
validate/<rule>/expect/<case>.json   # {"alerts": N}, {"matches": N} or expected log lines
```

## Variables

| Variable | Default | Description |
| --- | --- | --- |
| `ELASTALERT2_IMAGE` | `jertel/elastalert2:2.31.0` | image the checks run in (your version or registry mirror) |
| `ELASTALERT2_RULES_DIR` | `rules` | rule files |
| `ELASTALERT2_VALIDATE_DIR` | `validate` | test data |
| `ELASTALERT2_CONFIG_FILE` | | ElastAlert `config.yaml` (default: `config.yaml` if present) |
| `ELASTALERT2_FAIL_ON` | `error` | `error`, `warn` or `never`. Any other value fails the job. No report always fails, even with `never` |
| `ELASTALERT2_CUSTOM_MODULES_DIR` | | folder in this repository with custom Python packages (alerters, rule types, enhancements) |
| `ELASTALERT2_CUSTOM_MODULES_PROJECT` | | another GitLab project with custom packages, fetched with `CI_JOB_TOKEN`. In that project, allowlist this one under **Settings → CI/CD → Job token permissions** |
| `ELASTALERT2_CUSTOM_MODULES_REF` | | tag, branch or SHA of that project (default: its default branch). Pin a tag for reproducible runs |
| `ELASTALERT2_CUSTOM_MODULES_PATHS` | `custom_filters` | folders copied from that project |
| `ELASTALERT2_CUSTOM_MODULES_SSL_VERIFY` | `true` | `false` only for a self-signed GitLab without a CA bundle |
| `ELASTALERT2_VALIDATOR_VERSION` | `v1.0.3` | validator version, downloaded from the action repository |
| `ELASTALERT2_VALIDATOR_SHA256` | | optional `sha256:<hex>` the downloaded validator must have, see [Pin and verify](#pin-and-verify) |
| `ELASTALERT2_VALIDATOR_DIR` | | runners without internet: a copy of `validator/` in your repository |
| `VALIDATE_DEBUG` | `false` | debug mode: print commands, exit codes and output snippets, and run the validator's self-tests too (SELF-TESTS tile in the report) |
| `ELASTALERT2_SELF_TESTS` | `false` | run only the self-tests, without the debug output (a check when you pin a new image). A failed self-test blocks the job |
| `VALIDATE_RULE_NAME_CHARS` | `warn` | special characters in rule names: `error`, `warn` or `off` |
| `VALIDATE_MISSING_CUSTOM_ALERTER` | `error` | custom alerter that cannot be imported: `error` or `warn` |
| `VALIDATE_MIN_RUN_EVERY_SECONDS` / `VALIDATE_MAX_BUFFER_TIME_MINUTES` / `VALIDATE_MAX_QUERY_SIZE` | `60` / `60` / `10000` | high-load limits |
| `REPORT_EMAIL_ENABLED` | `false` | send the report by e-mail, see [Report e-mail](#report-e-mail-optional) |
| `REPORT_EMAIL_TO`, `_FROM`, `_SMTP_HOST`, `_SMTP_PORT` (`25`), `_SMTP_STARTTLS` (`false`), `_SMTP_SSL` (`false`), `_SMTP_SSL_VERIFY` (`true`), `_SMTP_USERNAME`, `_SMTP_PASSWORD` | | e-mail settings, used only when `REPORT_EMAIL_ENABLED` is `true` |

## Report e-mail (optional)

The e-mail is off by default and nothing needs an SMTP relay: the report is in
the job artifacts (`validation-report.html`), the merge request widget and the
pipeline **Tests** tab. To also e-mail it after every run:

```yaml
variables:
  REPORT_EMAIL_ENABLED: "true"
  REPORT_EMAIL_TO: "rules-team@example.com"
  REPORT_EMAIL_FROM: "ElastAlert CI <ci-no-reply@example.com>"
  REPORT_EMAIL_SMTP_HOST: "smtp.example.com"
```

Put `REPORT_EMAIL_SMTP_USERNAME` and `REPORT_EMAIL_SMTP_PASSWORD` in masked
CI/CD variables if the relay needs a login. The e-mail is sent from
`after_script`, also when the job failed (it then says ERROR, or NO REPORT;
when the validator could not be downloaded, a short NO REPORT notice is sent).
It never changes the job result: a missing setting or an SMTP error is a
`[warn]` line in the job log.

## Change the job

To change the job's stage, rules or tags, redefine the job in your
`.gitlab-ci.yml`. Your keys override the template's:

```yaml
stages: [validate, deploy]

elastalert2-rule-validator:
  stage: validate
  rules:
    - if: $CI_COMMIT_TAG
  tags: [docker]
```

Avoid `stage: .pre` when the validator is the only job: GitLab then creates no
pipeline ("The resulting pipeline would have been empty").

To build your own job instead, extend the hidden `.elastalert2-rule-validator`
job.

## Runners without internet

1. Mirror this repository into your GitLab instance, then include the template
   with `include: project:`.
2. Copy `validator/` from the action repository, at the same version, into your
   rules repository, and set `ELASTALERT2_VALIDATOR_DIR`. For debug mode and
   self-tests, also copy `schema-tests/` into the same parent folder (for
   example `ci/validator/` and `ci/schema-tests/`).
3. Use your registry mirror for `ELASTALERT2_IMAGE`.

See [`examples/no-internet.gitlab-ci.yml`](examples/no-internet.gitlab-ci.yml).

## Examples

* [`examples/basic.gitlab-ci.yml`](examples/basic.gitlab-ci.yml)
* [`examples/custom-modules-and-email.gitlab-ci.yml`](examples/custom-modules-and-email.gitlab-ci.yml)
* [`examples/no-internet.gitlab-ci.yml`](examples/no-internet.gitlab-ci.yml)

## Pin and verify

A tag can be moved by whoever controls the repository, so for supply-chain
safety pin and verify both files the job uses:

* **The template.** Release tags are never moved, but you can check the file
  too. With `include: remote`, GitLab 17.9 and later checks a Subresource
  Integrity hash:

  ```yaml
  include:
    - remote: "https://raw.githubusercontent.com/kingchun1991/elastalert2-rule-validator-gitlab-ci/v1.0.3/templates/elastalert2-rule-validator.yml"
      integrity: "sha256-<base64 of the file's SHA-256>"
  ```

  Compute the value from the file you reviewed:
  `curl -s <url> | openssl dgst -sha256 -binary | openssl base64 -A`.
  With `include: project`, set `ref:` to a commit SHA of your mirror.
* **The validator.** Set `ELASTALERT2_VALIDATOR_SHA256`. The job computes a
  digest over the validator's file names and contents (independent of how the
  archive is compressed), prints it as `validator digest: sha256:...`, and
  stops before running anything when it differs. The digest of each release is
  in the [CHANGELOG](CHANGELOG.md). With `ELASTALERT2_VALIDATOR_DIR` nothing is
  downloaded, so nothing needs verifying.

## Versioning

Include a tag (`v1.0.3`) rather than `main`.
`ELASTALERT2_VALIDATOR_VERSION` defaults to the same version as the template.
Release tags are never moved.

## License

Apache-2.0.
