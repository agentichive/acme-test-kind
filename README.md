# acme-test-kind

Test agent kind for AgenticHive local self-serve kinds (KIND-07). It is not a
real coding agent: `acme` is a small fixture CLI that prints its argv/env and
behaves like a terminal agent, so a platform release can be accepted without a
third-party CLI.

Each release `v<version>` carries `acme-linux-amd64.tar.gz` and the
`manifest.yaml` that installs it (pinned by sha256). Assets are built by
`internal/kindspec/testkind/acme/release` in the cpanel repository.
