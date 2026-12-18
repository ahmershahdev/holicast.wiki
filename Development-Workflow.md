## Development workflow

```bash
uv run ruff check .
uv run mypy holicast benchmarks
uv run python -m pytest --cov=holicast
node --test tests/edge-security.test.mjs
uv run python scripts/build_site.py
uv build
```

```mermaid
flowchart LR
    A["Feature branch"] --> B["Local lint, types and tests"]
    B --> C["Pull request"]
    C --> D["Python 3.11–3.14 CI<br/>edge tests · package build"]
    D --> E["Review and squash merge"]
    E --> F["Protected main"]
    F --> G["Documentation build"]
    F --> H["Manual trusted<br/>PyPI publishing"]
```

Follow [AGENTS.md](https://github.com/ahmershahdev/holicast/blob/main/AGENTS.md) for repository conventions. Test changes offline with small fixtures. The [security model](https://github.com/ahmershahdev/holicast/blob/main/docs/security.md) explains CSP nonces, rate limiting, cache invalidation and fallback navigation.

## CI and release

The protected main branch accepts squash-merged pull requests. CI tests supported Python versions, checks lint and types, builds the package and site, and runs the Node.js offline and security tests. The publication workflow is manually triggered on main using PyPI trusted publishing.

- [CI runs](https://github.com/ahmershahdev/holicast/actions/workflows/ci.yml)
- [Publish workflow](https://github.com/ahmershahdev/holicast/blob/main/.github/workflows/publish.yml)


## Five-user Docker audit

Run `uv run python scripts/browser_audit.py` with Docker and Compose available. Five independent Playwright containers exercise the private HTTPS documentation deployment at 320, 390, 768, 1024 and 1440 pixels. The browser audit workflow runs for documentation and delivery changes. [Browser audit workflow](https://github.com/ahmershahdev/holicast/actions/workflows/browser-audit.yml).
