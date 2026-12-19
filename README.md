# ElastAlert2 Rule Validator: GitLab CI template

[![Test template](https://github.com/kingchun1991/elastalert2-rule-validator-gitlab-ci/actions/workflows/test-template.yml/badge.svg)](https://github.com/kingchun1991/elastalert2-rule-validator-gitlab-ci/actions/workflows/test-template.yml)

This GitLab CI template validates [ElastAlert2](https://github.com/jertel/elastalert2)
rules **offline**, inside the ElastAlert2 image you run in production. It never
connects to Elasticsearch or OpenSearch and never sends an alert. Each rule is
checked, run against sample logs when you provide them, and reported as
**ERROR / WARN / PASS**. Any ERROR fails the job.

It runs the same validator as the GitHub Action
[elastalert2-rule-validator-action](https://github.com/kingchun1991/elastalert2-rule-validator-action).
That page documents the checks, test data, expect formats and reports in full.

## Quick start

```yaml
# .gitlab-ci.yml
include:
  - remote: "https://raw.githubusercontent.com/kingchun1991/elastalert2-rule-validator-gitlab-ci/v1.0.0/templates/elastalert2-rule-validator.yml"

variables:
  ELASTALERT2_IMAGE: "jertel/elastalert2:2.31.0"   # the version you run
```

The job `elastalert2-rule-validator` runs in the `test` stage on tags, merge
requests, the default branch and **Run pipeline**. Results appear in:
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
| `ELASTALERT2_FAIL_ON` | `error` | `error`, `warn` or `never` |
| `ELASTALERT2_CUSTOM_MODULES_DIR` | | folder in this repository with custom Python packages (alerters, rule types, enhancements) |
| `ELASTALERT2_CUSTOM_MODULES_PROJECT` | | another GitLab project with custom packages, fetched with `CI_JOB_TOKEN`. In that project, allowlist this one under **Settings → CI/CD → Job token permissions** |
| `ELASTALERT2_CUSTOM_MODULES_REF` | | tag, branch or SHA of that project (default: its default branch). Pin a tag for reproducible runs |
| `ELASTALERT2_CUSTOM_MODULES_PATHS` | `custom_filters` | folders copied from that project |
| `ELASTALERT2_CUSTOM_MODULES_SSL_VERIFY` | `true` | `false` only for a self-signed GitLab without a CA bundle |
| `ELASTALERT2_VALIDATOR_VERSION` | `v1.0.0` | validator version, downloaded from the action repository |
| `ELASTALERT2_VALIDATOR_DIR` | | runners without internet: a copy of `validator/` in your repository |
| `VALIDATE_RULE_NAME_CHARS` | `warn` | special characters in rule names: `error`, `warn` or `off` |
| `VALIDATE_MISSING_CUSTOM_ALERTER` | `error` | custom alerter that cannot be imported: `error` or `warn` |
| `VALIDATE_MIN_RUN_EVERY_SECONDS` / `VALIDATE_MAX_BUFFER_TIME_MINUTES` / `VALIDATE_MAX_QUERY_SIZE` | `60` / `60` / `10000` | high-load limits |
| `REPORT_EMAIL_ENABLED`, `REPORT_EMAIL_TO`, `_FROM`, `_SMTP_HOST`, `_SMTP_PORT`, `_SMTP_STARTTLS`, `_SMTP_SSL`, `_SMTP_USERNAME`, `_SMTP_PASSWORD` | | optional report e-mail, sent from `after_script`. The e-mail works in old Outlook desktop and in dark mode |

## Change the job

To change the job's stage, rules or tags, redefine the job in your
`.gitlab-ci.yml`. Your keys override the template's:

```yaml
elastalert2-rule-validator:
  stage: .pre
  rules:
    - if: $CI_COMMIT_TAG
  tags: [docker]
```

To build your own job instead, extend the hidden `.elastalert2-rule-validator`
job.

## Runners without internet

1. Mirror this repository into your GitLab instance, then include the template
   with `include: project:`.
2. Copy `validator/` from the action repository, at the same version, into your
   rules repository, and set `ELASTALERT2_VALIDATOR_DIR`.
3. Use your registry mirror for `ELASTALERT2_IMAGE`.

See [`examples/no-internet.gitlab-ci.yml`](examples/no-internet.gitlab-ci.yml).

## Examples

* [`examples/basic.gitlab-ci.yml`](examples/basic.gitlab-ci.yml)
* [`examples/custom-modules-and-email.gitlab-ci.yml`](examples/custom-modules-and-email.gitlab-ci.yml)
* [`examples/no-internet.gitlab-ci.yml`](examples/no-internet.gitlab-ci.yml)

## Versioning

Include a tag (`v1.0.0`) rather than `main`.
`ELASTALERT2_VALIDATOR_VERSION` defaults to the same version as the template.

## License

Apache-2.0.
