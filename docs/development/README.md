# orbit-cloud-aws: development

The supported Python range is declared in `pyproject.toml`. Local checks do not establish hosted CI or cloud-service compatibility.

```bash
python -m pip install -e '.[dev]'
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
pip-audit --skip-editable --progress-spinner off
python -m build
```

Provider tests use fake SDK clients and do not require cloud credentials. Live inventory checks must be separately opted in and run against a dedicated non-production account/project/subscription.

The current local quality matrix passes on CPython 3.11, 3.12, 3.13, and 3.14: all 10 tests, Ruff
lint and format checks, strict mypy, and wheel/sdist builds pass on each interpreter. These checks
use a fake Resource Explorer client; they do not verify AWS permissions, service availability, or
hosted CI.

## Release readiness

Before publishing a release, verify the candidate source, SDK dependency set, and artifacts:

- Require hosted Python 3.11–3.14 CI, dependency audit, and wheel/source builds on the exact release
  commit. CI installs each built archive into a separate temporary target without resolving
  dependencies and verifies imports from both. Inspect package metadata and archive contents; do
  not use the local fake-client matrix as hosted or service evidence.
- Check supported `aiobotocore` and botocore constraints against the Resource Explorer Search API
  request, response, timeout, and async client lifecycle used here. Keep SDK bounds in sync with
  the contract compatibility evidence.
- Preserve fake-backed coverage for ARN/scope matching, provider filter translation, page-size and
  continuation-token behavior, partial provider errors, cancellation, timeout/concurrency bounds,
  and client cleanup. Confirm provider-specific behavior remains explicit in the public docs.
- Review least-privilege `Search` access for the selected view, Resource Explorer view/index
  prerequisites, region and filter coverage, and the meaning of partial or eventually consistent
  results. Keep any `GetView` permission used for separate view setup or inspection out of the
  workload identity. The adapter does not configure indexes or establish complete account inventory.
- Treat resource identifiers, scopes, and page tokens as potentially sensitive. Verify examples,
  error mapping, and logs do not expose raw provider payloads or sensitive values.
- Confirm changelog, supported Python range, package metadata, and alpha status match the release
  candidate. Any live inventory check must be separately opted in and use a dedicated non-production
  account and view.
