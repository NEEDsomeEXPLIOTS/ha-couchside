# Couchside Home Assistant Integration — Copilot Instructions

## What this project is
Custom Home Assistant integration (domain: `couchside`) for the Couchside
LAN-only remote-control agent running on SteamOS/Bazzite/Linux gaming boxes.
HACS-installable: code lives in `custom_components/couchside/`. Everything is
written in async Python against the Home Assistant component API.

## Ground rules
- Minimum supported HA version: 2024.11.0. Do not use APIs deprecated before
  then or propose backports to older versions.
- Target agent API version 2.9.88+. Do not invent REST endpoints — known
  endpoints are `/api/status` and `/api/tv`. If a new endpoint is needed,
  mark it clearly as TODO with a comment so it gets verified against the agent.
- Never hardcode credentials or tokens. Auth is a bearer token supplied via
  the config entry / options flow.

## Architecture conventions
- Data flows through a `DataUpdateCoordinator` polling every 30 seconds
  (interval lives in const.py — do not change it silently).
- Entities subclass `CoordinatorEntity` and use `DeviceInfo` with
  `_attr_has_entity_name = True`. Device grouping comes from the config entry.
- Adding a new entity platform = new `<platform>.py` file, wire it into
  `async_setup_entry()`, register it in `PLATFORMS` in `const.py`, and add
  the platform import to `manifest.json`. Nothing else.
- All I/O is `async/await`; use `aiohttp` (or whatever is already imported in
  the existing HTTP helper) — never `requests`.

## Code style
- Follow HA developer docs style: type hints on public functions, f-strings,
  `from __future__ import annotations` at top of files.
- Linter is ruff; keep line length ≤ 88.
- Keep diffs minimal: modify only what the task requires, never reformat
  untouched code.

## When answering
- Reply with diffs or only the changed functions unless asked for full files.
- If unsure of an entity state mapping or API response shape, say so and ask
  instead of guessing field names.
