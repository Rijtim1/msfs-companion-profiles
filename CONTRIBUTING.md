# Contributing a profile

1. Fork and create `profiles/<id>/` (kebab-case id, e.g. `fenix-a320`).
2. Add `profile.yaml`, `README.md` (aircraft, addon version, what's covered) and `verified-variables.md` (every LVAR/event you used, the values you observed, and the addon version you checked them on).
3. Validate locally (once the validator is published in 0.2): `npx msfs-companion-profile-schema validate profiles/<id>/profile.yaml`.
4. Open a pull request. CI validates every profile; a maintainer reviews each one.

## Rules

- Profiles are data only. Variable names must be plain identifiers.
- Anything that moves gear, flaps, throttle, parking brake, autopilot or fuel selection must be marked `flight_critical: true`. Such profiles, and profiles using calculator code, are flagged in the catalog.
- Don't include vendor logos or copyrighted manuals; describe what you verified in your own words.
