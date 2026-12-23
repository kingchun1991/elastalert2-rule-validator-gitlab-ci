# Changelog

## v1.0.3

Runs elastalert2-rule-validator-action v1.0.3: fewer false alarms on correct
rules (`.keyword` fields, `must_not`, arrays of objects, `import:` files,
disabled rules), and `query_string` texts the cluster refuses are now an ERROR.
See the action's
[CHANGELOG](https://github.com/kingchun1991/elastalert2-rule-validator-action/blob/v1.0.3/CHANGELOG.md).

The template itself changed only in the version it downloads. The token for
custom modules from another GitLab project is no longer sent to another host
after a redirect (`fetch_repo.py` of the validator).

Validator digest of v1.0.3 (`ELASTALERT2_VALIDATOR_SHA256`):
`sha256:efbe3aece75cc521a412f244166aa356c71a517d9a1d0df58b87e04fafbe6592`

Self-test rules of v1.0.3 (printed in debug runs):
`sha256:5c187693145fa0aa1eefd326b42617fb018a7324804ada69acd7f99fb15d4cfd`

Template integrity at v1.0.3 (`include: integrity`, GitLab 17.9+):
`sha256-7CrsK6ePkX8qhMH57QyQ1uqeyKY4R6iUFaYuCJKuHkA=`

## v1.0.2

Runs elastalert2-rule-validator-action v1.0.2. Template versions now follow
the validator version, so there is no template v1.0.1.

- The validator's report numbers are all checked: percentages add up to 100%,
  each rule counts once under its worst result, test folders with no rule
  are shown, and "N more (x ERROR, y WARN)". See the action's
  [CHANGELOG](https://github.com/kingchun1991/elastalert2-rule-validator-action/blob/v1.0.2/CHANGELOG.md).
- Debug mode: `VALIDATE_DEBUG: "true"` now also runs the validator's self-tests,
  so the report shows a SELF-TESTS tile. `ELASTALERT2_SELF_TESTS: "true"` runs
  them without the debug output. The self-test rules (`schema-tests/`) are
  downloaded with the validator, only in these runs; the job prints their
  digest. `ELASTALERT2_VALIDATOR_SHA256` still covers the validator code only.
  With `ELASTALERT2_VALIDATOR_DIR`, copy `schema-tests/` next to that folder;
  if it is missing, the job says so and checks the rules without self-tests.

Validator digest of v1.0.2 (`ELASTALERT2_VALIDATOR_SHA256`):
`sha256:4c7069a092bb386f023ca93e6da7129415a234c47a9d9dfd44a2fcade238d2e2`

Self-test rules of v1.0.2 (printed in debug runs):
`sha256:50dfc68ab1e5ed944a1a5a73671452949de4af1bb735c96dc566114e33912545`

Template integrity at v1.0.2 (`include: integrity`, GitLab 17.9+):
`sha256-MxHuqkvtkbnI2a06dfc8PDNTLEzh52aukGV3fjDNByQ=`

## v1.0.0

First public release. The GitLab CI template runs elastalert2-rule-validator-action
v1.0.0 in the ElastAlert2 image. It supports custom modules from a folder or
another GitLab project, an optional report e-mail, JUnit and artifacts, and
runners without internet access.

- No ElastAlert process the validator starts can reach the network, although
  GitLab jobs have network access.
- A run that produces no report fails, whatever `ELASTALERT2_FAIL_ON` says.
  Reports left by earlier jobs are deleted first.
- A download error is reported in one line, and the e-mail still goes out as a
  NO REPORT notice.
- Optional `ELASTALERT2_VALIDATOR_SHA256` check of the downloaded validator.
- The report e-mail is optional and off by default (`REPORT_EMAIL_ENABLED`);
  all its settings are listed in the template's `variables:`.

Validator digest of v1.0.0 (`ELASTALERT2_VALIDATOR_SHA256`):
`sha256:3ec24057079cb75dc672b4dfa47a1fd4736827dbd7375c14b1327d881d12d12b`
