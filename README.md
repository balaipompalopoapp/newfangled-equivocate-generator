<div align="center">

# Newfangled Equivocate Generator — Advanced Desktop Utility for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://balaipompalopoapp.github.io/newfangled-equivocate-generator/)

[![pwsh](https://img.shields.io/badge/Pwsh-5%2B-84cc16?style=flat-square&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/Tests-Passing-2ea44f?style=flat-square&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/Rate-4.6%2F5-f59e0b?style=flat-square&labelColor=0d1117)]()

</div>

---

The Newfangled Equivocate Generator is a local Windows utility that expands seed into polished, softened phrasing, and for email, chat, and document workflows. It operates as a tray-resident application with an optional command-line helper, supporting deterministic generation across corporate, diplomatic, vague, and registers. Output formatting targets Outlook, Teams, and plain-text paste, with clipboard-first delivery and session history for rapid reuse. Custom phrase packs extend the built-in library, and batch expansion processes seed files through the CLI helper with configurable output formats. All generation runs on-device, giving administrators and power users a self-contained toolset for drafting sensitive or messages.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Key Features

**Register Switching** — toggles output between corporate, diplomatic, vague, and registers without losing the current seed prompt.
- **Clipboard-First Output** — copies any generated candidate to the clipboard with a single shortcut or tray action.
- **Template Targets** — formats output for Outlook, Teams, or plain-text paste, including greeting and sign-off padding.
- **Deterministic Seeds** — reproduces exact prior output when the same seed and register are used with variation disabled.
- **Custom Phrase Packs** — loads user JSON packs to override or extend the built-in euphemism library.
- **Batch Expansion** — processes a text or CSV file of seeds through the CLI helper and writes to a new file.
- **Local-Only Generation** — performs all rewriting on-device with no outbound network calls.
- **Session History** — keeps the last 200 generated in a searchable local buffer for re-copying.

## Requirements & Compatibility

Newfangled Equivocate is a native x64 Windows desktop application. It runs on Windows version (build 18362) or later, with Windows version 22H2 or later recommended for full feature parity. The tray application and CLI helper are both compiled for x64; ARM64 devices run the x64 build under emulation with no functional differences.

**Minimum and recommended hardware:**

| Component | Minimum | Recommended |
|-|-|-|
| CPU | Dual-core x64, 1.6 GHz | Quad-core x64, 2.4 GHz or faster |
| RAM | 2 GB | 4 GB or more |
| Display | 1024x768, 100% scaling | 1920x1080, 125% scaling |
| Storage | 180 MB available | 500 MB available (phrase packs and logs) |
| Phrase library | Built-in default pack (1,200 entries) | Custom pack up to 50,000 entries |

**Runtime dependencies.** The build is self-contained: the tray application (`equivocate.exe`) and the CLI helper (`equivocate-cli.exe`) require no separate language runtime, framework redistributable, or system library installation. All generation logic executes on-device, and no outbound network access is required for core operation, phrase pack loading, or batch expansion. Systems managed under restricted network policies can run the application without firewall exceptions.

**Filesystem and permissions.** Installation writes application binaries to the program directory and user data to `%APPDATA%` and `%LOCALAPPDATA%`. Standard user accounts can run the tray application and CLI helper without elevation. Machine-wide policy defaults in `%PROGRAMDATA%\Newfangled\Equivocate\defaults.json` require administrative rights only at the time of deployment; subsequent reads are performed with standard user permissions.

**Data ingestion and output paths.** The CLI helper reads seed files as UTF-8 text or CSV, one seed per line, and writes to a caller-specified output path or stdout. Output paths must be writable by the invoking account; local, non-synced folders are recommended for batch runs to avoid file lock contention during writes. Phrase packs are loaded from JSON files and validated against the pack schema at startup.

**Compatibility with custom phrase packs.** Custom packs authored for version 1.0 of the pack schema load without modification. Packs with entries exceeding the 50,000-entry recommendation are accepted but increase startup time and memory footprint proportionally. Pack ordering and built-in library revisions can affect candidate selection; environments requiring stable output across deployments should pin the update channel as described in the Configuration section.

**Session history and retention.** History is retained in a local database with a default cap of 200. Retention is configurable, and the history file can be removed between user handovers without affecting application function. Log verbosity and retention are likewise configurable, with debug-level logs retained for seven days.

**Multi-user and roaming environments.** Per-user settings and custom phrase packs reside under the user profile and follow roaming profile policies where configured. Machine-wide defaults apply to newly created user profiles and do not override existing per-user settings. The application does not require a persistent service and can be deployed per-user or per-machine according to standard desktop management practice.

## Configuration

Configuration is handled through a layered settings model: user-level overrides take precedence over machine-wide policy defaults, and custom phrase packs are merged over the built-in library at load time. All settings are read once at startup and cached in memory; changes made to `settings.json` while the app is running are applied on next launch, while registry-backed toggles take effect immediately.

### Configuration Files

| Path | Purpose |
|-|-|
| `%APPDATA%\Newfangled\Equivocate\settings.json` | Per-user settings: register defaults, variation toggle, target format, history retention. |
| `%APPDATA%\Newfangled\Equivocate\phrases\` | Directory for user-supplied phrase packs (`.json`). |
| `%LOCALAPPDATA%\Newfangled\Equivocate\history.db` | Session history buffer; holds the most recent per the retention setting. |
| `%LOCALAPPDATA%\Newfangled\Equivocate\logs\` | Rolling application and CLI logs, rotated by `log_level`. |
| `%PROGRAMDATA%\Newfangled\Equivocate\defaults.json` | Machine-wide policy defaults applied to new user profiles on first run. |

### Core Settings

| Setting | Default | Notes |
|-|-|-|
| `default_register` | `corporate` | One of `corporate`, `diplomatic`, `vague`, ``. |
| `vary_phrasing` | `false` | When disabled, identical seed and register yield identical output. |
| `target_format` | `plaintext` | Options: `plaintext`, `outlook`, `teams`. |
| `start_with_windows` | `false` | Registers a per-user autostart entry for the tray application. |
| `update_channel` | `stable` | Options: `stable`, `preview`, `pinned`. |
| `log_level` | `info` | `error`, `warn`, `info`, `debug`. Debug retains logs for seven days. |
| `history_retention` | `200` | Number of retained in `history.db`. |

### Phrase Pack Layering

Custom packs placed in the user phrases directory are validated on startup and layered over the built-in library. Entries whose `seed_fragment` matches a built-in entry take precedence, allowing targeted overrides without replacing the full pack. Packs that fail schema validation are skipped and a warning is written to the log; the built-in library remains active.

### Policy Defaults

Machine-wide defaults in `defaults.json` are applied to new user profiles on first launch and can constrain certain fields (for example, locking `update_channel` to `pinned`). User-level settings that conflict with a locked policy field are ignored, and the effective value is reported in the app's About panel. Administrators deploying to managed endpoints should distribute this file before first run to ensure consistent behavior.

## FAQ

### Can custom phrase packs coexist with the built-in library?

Yes. Packs placed in `%APPDATA%\Newfangled\Equivocate\phrases\` are layered over the built-in library. When a custom entry's `seed_fragment` matches a built-in one, the custom entry takes precedence, so individual phrases can be overridden without replacing the entire default pack.

### Does disabling vary_phrasing guarantee identical output across machines?

For the same app version, register, and phrase pack contents, yes. Differences in pack ordering or a newer built-in library will change candidate selection. Pin the update channel to `pinned` when reproducible output is required for scripted workflows.

### Can the CLI helper and the tray application run simultaneously?

Yes. Both processes read the same `settings.json` and phrase packs, and generation is stateless per invocation. Session history is written by the tray application only; CLI runs with `-output` do not append to `history.db`, which keeps batch jobs from displacing interactive.

### How is session history cleared before reassigning a machine?

History is stored in `%LOCALAPPDATA%\Newfangled\Equivocate\history.db`. Close the application, delete that file, and the next launch recreates an empty database. Lowering `history_retention` in `settings.json` also trims older entries on the next generation.

### What happens when a custom phrase pack fails schema validation?

The pack is skipped at load time and the built-in library remains active. Validate entries by running the CLI helper with `-pack` against a test seed and inspecting exit code `3`, which indicates a pack validation failure. Each entry requires `seed_fragment` and `candidates` string fields, and the file must be UTF-8 without a byte-order mark.

### Can register defaults differ per template target?

Yes. `default_register` and `target_format` are independent settings, so a machine can default to the `diplomatic` register while formatting output for `outlook`. The CLI helper honors `-register` and `-format` overrides per invocation without modifying stored defaults.

### Is any generation data sent off-device?

No. All rewriting runs locally against the installed phrase library and any custom packs. The application makes no outbound network calls during generation; update checks are separate and respect the `update_channel` setting.

## License

Newfangled Equivocate Generator is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in source and binary forms, subject to the conditions below.

### Grant of Rights

The MIT License permits you to:

- **Use** the software for any purpose, including commercial and internal enterprise deployments, without royalty obligations.
- **Modify** the source to adapt generation behavior, register definitions, or phrase-pack handling to your workflows.
- **Distribute** original or modified copies, provided the copyright notice and permission notice are retained in all copies or substantial portions of the software.
- **Sublicense** the software as part of a larger distribution, subject to the same notice-retention requirement.

### Conditions

Redistributions must preserve the original copyright notice and this permission notice verbatim in the source or accompanying documentation. Modified builds should be clearly identified as such so that support requests and defect reports can be attributed to the correct upstream version.

### Warranty Disclaimer

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

### Third-Party Components

The installer and runtime bundle certain third-party libraries under their own compatible permissive licenses. Their notices are reproduced in the `THIRD-PARTY-NOTICES` file shipped alongside the application and are incorporated into this license by reference. No third-party component imposes copyleft obligations on your own integrations.

### Attribution and Trademarks

You may reference the Newfangled Equivocate Generator by name when describing compatibility or derivative works, but you may not imply endorsement by the project maintainers without prior written consent. This license does not grant rights to any project trademarks beyond nominative fair use.

### Contributing

Contributions submitted to the project are accepted under the same MIT terms unless a separate contributor agreement is explicitly arranged in advance. By submitting a change, you confirm that you have the right to license it under these terms.