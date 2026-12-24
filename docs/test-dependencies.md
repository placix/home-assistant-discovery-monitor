# Home Assistant test dependencies

## Supported test environments

The dependency review on 2026-12-13 found these matching Core/frontend pairs:

| Purpose | Home Assistant Core | Frontend | Pytest fixture package |
| --- | --- | --- | --- |
| Full Python test suite | 2026.10.4 | 20260930.5 | pytest-homeassistant-custom-component 0.13.375 |
| Native compatibility tests | 2026.11.3 | 20261028.8 | Not installed |
| Native compatibility tests, newer stable Core | 2026.12.2 | 20261125.5 | Not installed |

`pytest-homeassistant-custom-component` 0.13.375 requires exactly Core 2026.10.4.
The fixture package determines the Core version for pytest. In
`requirements_test.txt`, the frontend and `habluetooth` pins follow the
component manifests shipped with that Core release.

Core 2026.10.4 specifies `habluetooth==7.1.2`. The transitive requirement
`habluetooth>=4.0` also allows 10.0.1, which lacks the `recover_adapter`
function patched by the Bluetooth fixture. This breaks setup for every test.
Before pytest, CI runs `pip check` and compares both installed packages with
their Core manifests to catch incompatibilities that pip alone would miss.

## Dependabot updates

The `home-assistant-test-stack` group combines version updates for the fixture
package, frontend, `habluetooth` and any explicitly declared Core dependency. With no separate
Core requirement in the pytest environment, Dependabot cannot independently
raise it past the fixture package's exact requirement.

Dependabot may propose a newer package before a compatible fixture is
available. Check the manifest versions together when reviewing a grouped PR.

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
its matching frontend and `habluetooth` together and run all checks. Reassess
the native version targets then and keep their regression coverage if it can
run in the main test environment.

## Sources

- [Fixture package metadata](https://pypi.org/pypi/pytest-homeassistant-custom-component/json)
- [Core package metadata](https://pypi.org/pypi/homeassistant/json)
- [Frontend package metadata](https://pypi.org/pypi/home-assistant-frontend/json)
- [Core 2026.10.4 frontend manifest](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/frontend/manifest.json)
- [Core 2026.10.4 Bluetooth manifest](https://github.com/home-assistant/core/blob/2026.10.4/homeassistant/components/bluetooth/manifest.json)
- [Core 2026.11.3 frontend manifest](https://github.com/home-assistant/core/blob/2026.11.3/homeassistant/components/frontend/manifest.json)
- [Core 2026.12.2 frontend manifest](https://github.com/home-assistant/core/blob/2026.12.2/homeassistant/components/frontend/manifest.json)
- [Dependabot groups](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference#groups--)
