# Home Assistant test dependencies

## Supported test environments

The dependency review on 2026-12-13 found these matching Core/frontend pairs:

| Purpose | Home Assistant Core | Frontend | Pytest fixture package |
| --- | --- | --- | --- |
| Full Python test suite | 2026.10.4 | 20260930.5 | pytest-homeassistant-custom-component 0.13.375 |
| Native compatibility tests | 2026.11.3 | 20261028.8 | Not installed |
| Native compatibility tests, newer stable Core | 2026.12.2 | 20261125.5 | Not installed |

`pytest-homeassistant-custom-component` 0.13.375 is still the newest published
fixture package and requires exactly Core 2026.10.4. No published replacement
currently supports Core 2026.11.3 or 2026.12.2. Do not bypass this dependency with
`--no-deps`, or install a newer Core over the fixture package.

Core is intentionally not pinned independently in `requirements_test.txt`:
the fixture package is the source of its exact version. The frontend is pinned
to the requirement in that Core release's `components/frontend/manifest.json`.
Core's wheel metadata does not include that component requirement, so a
successful pip installation alone does not establish frontend compatibility.
The validation workflow checks both `pip check` and the installed frontend
against Core's manifest before running pytest.

## Dependabot updates

The `home-assistant-test-stack` group combines version updates for the fixture
package, frontend and any explicitly declared Core dependency. With no separate
Core requirement in the pytest environment, Dependabot cannot independently
raise it past the fixture package's exact requirement.

Grouping is not itself a compatibility guarantee. A grouped frontend update can
still be incompatible while the fixture package has not caught up; the manifest
check must remain green before merging. Do not merge frontend-only updates just
because the existing integration tests pass.

PR #4 proposes frontend 20261125.1, which is not the matching frontend for either
Core 2026.10.4 or 2026.11.3. PR #5 proposes Core 2026.11.3 against fixtures that
require 2026.10.4, and fails dependency resolution. Neither individual update
should be merged unchanged. This branch replaces the independent Core pin and
adds coordinated validation; the existing PRs can be closed as superseded once
the replacement is reviewed and accepted.

Frontend 20261125.6 is newer than the frontend required by the newest stable
Core checked here (2026.12.2 requires 20261125.5). It is deliberately not selected
just because it is the latest frontend package.

## Native runtime coverage

The native tests remain necessary while the pytest fixtures trail newer Core
releases. The workflow creates separate clean environments for 2026.11.3 and
2026.12.2, installs Core, then reads the exact frontend, Bluetooth, USB and Hass.io
requirements from that installed Core's component manifests. These environments
never install the version-bound pytest fixture package.

`python -m tests.ha_compatibility` exercises real Bluetooth service-info objects,
the native flow manager and event bus, and storage reset/restart interleavings.
It also verifies that removing a model rule permits future matching events.
It is a targeted runtime check, not the full pytest suite or a physical Bluetooth
hardware test. The browser suite tests the integration's panel in Chromium with
mocked Home Assistant connections; it does not test the complete HA frontend.

When a newer compatible fixture package is published, update the fixture and
its matching frontend together and run all checks. Reassess the separate native
version targets then; keep their regression coverage even if it can eventually
run in the main test environment.

## Sources

- [Fixture package metadata](https://pypi.org/pypi/pytest-homeassistant-custom-component/json)
- [Core package metadata](https://pypi.org/pypi/homeassistant/json)
- [Frontend package metadata](https://pypi.org/pypi/home-assistant-frontend/json)
- [Core 2026.10.4 frontend manifest](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/frontend/manifest.json)
- [Core 2026.11.3 frontend manifest](https://github.com/home-assistant/core/blob/2026.11.3/homeassistant/components/frontend/manifest.json)
- [Core 2026.12.2 frontend manifest](https://github.com/home-assistant/core/blob/2026.12.2/homeassistant/components/frontend/manifest.json)
- [Dependabot groups](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference#groups--)
