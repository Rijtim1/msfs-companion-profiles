# MSFS Companion — Aircraft Profiles

Community aircraft profiles for **MSFS Companion**, a virtual first officer and flight engineer for Microsoft Flight Simulator 2024.

A profile is a plain YAML data file. It tells the companion how a specific aircraft's switches work (standard sim events, LVARs, PMDG events), which first-officer items apply, and settings for modules such as the A2A engine manager. Profiles contain **no executable code**.

## Layout

```
profiles/<id>/profile.yaml          the profile
profiles/<id>/README.md             aircraft, addon version, what's covered, known gaps
profiles/<id>/verified-variables.md variables checked live in the sim, with values
```

## Installing a profile

Coming in MSFS Companion 0.2:

```
companion profiles install <id>
```

The studio (0.3) will also have a "Browse profiles" tab. Your own tweaks live in a separate overlay file, so updating a profile never loses them.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT
