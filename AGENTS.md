# Repository instructions

- Follow the [development and verification guide](docs/conventions.md).
  Use the [documentation pattern](.agents/skills/docs-pattern/SKILL.md)
  when organizing guides. Keep deployment instructions in docs/running.md.
- Use POSIX sh and LF line endings. Preserve literal environment parsing,
  file permissions and staged certificate export. Keep credentials, private
  keys, generated overrides and ACME state out of source control and logs.
- For script changes, run shell syntax checks, ShellCheck and the relevant
  isolated fixtures in tests/run.sh and tests/auth.py. Report skipped checks.
  Live deployment and Docker integration are separate from fixture tests.
