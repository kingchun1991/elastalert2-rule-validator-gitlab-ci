# Changelog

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
