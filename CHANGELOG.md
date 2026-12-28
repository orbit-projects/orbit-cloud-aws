# Changelog

All notable changes to `orbit-cloud-aws` are recorded here. This project is in alpha; APIs may change before a stable release.

## Unreleased

- Remove stale local test, lint, type-check, and build results from the development guide.
- Correct the workload IAM guidance to require only Resource Explorer `Search` for this adapter.
- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.
- Document local workspace installation because the Cloud capability and AWS adapter are not
  available on public PyPI.

## 0.1.0a1

- Initial asynchronous, read-only adapter for the `orbit-cloud` inventory contract.
- Added bounded requests, explicit client lifecycle, sanitized provider errors, and fake-client tests.
- Documented the supported Python 3.11–3.14 range.
