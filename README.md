# MonoAshi

[繁體中文](README.zhhant.md) · **English** · [日本語](README.ja.md)

![Monogatari Assistant](Title.png "Monogatari Assistant")

> An open-source, cross-platform writing assistant built for novelists and storytellers. Keep your manuscript, chapters, outline, characters, worldbuilding, timelines, writing goals, and proofreading in one local project—without jumping between apps from first idea to final draft.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE.md)
[![Version](https://img.shields.io/badge/Version-0.9.31-006a60)](dart_edition/pubspec.yaml)
[![Languages](https://img.shields.io/badge/UI-ZH--TW%20%7C%20EN%20%7C%20JA-006a60)](dart_edition/assets/help/manifest.json)
[![Flutter](https://img.shields.io/badge/Flutter-Material%203-02569B?logo=flutter)](dart_edition/pubspec.yaml)

[Website](https://heyairu.github.io/MonoAshi-FE/) · [Download (Releases)](https://github.com/Heyairu/MonoAshi-FE/releases) · [User Guide](docs/GUIDE.md) · [Issues](https://github.com/Heyairu/MonoAshi-FE/issues)

---

## App Preview

![MonoAshi chapter and manuscript workspace](docs/assets/screenshots/writing.webp)
<sub>Chapter & manuscript workspace (demo project: *Between the Starry Seas*)</sub>

| Characters | Worldbuilding |
| --- | --- |
| ![MonoAshi character workspace](docs/assets/screenshots/characters.webp) | ![MonoAshi worldbuilding workspace](docs/assets/screenshots/world.webp) |
| **Timeline & State Snapshots** | **Proofreading** |
| ![MonoAshi timeline workspace](docs/assets/screenshots/timeline.webp) | ![MonoAshi proofreading workspace](docs/assets/screenshots/proofreading.webp) |

---

## Everyday Features for Writers

### Writing & Manuscript Management
- **Chapter tree & distraction-free plain-text editor**: Organize long-form manuscripts into nested folders and chapters with live word counts and quick filtering.
- **CJK & multilingual typing comfort**: Automatic first-line indentation, configurable full-width/half-width indent, a punctuation panel for hard-to-type symbols, double-click word / triple-click visual-line selection, and optional overwrite mode.
- **Writing goals & progress dashboard**: Docked on the right or collapsed automatically on narrower windows, tracking:
  - **Daily goal** (default 1,000 net words across all local projects)
  - **Chapter & book word counts** (defaults: 2,000 / 100,000 words, with local defaults and per-project overrides)
  - **Update plans, foreshadowing payoff, and revision progress**
- **Find & replace**: Plain-text and regex search with match-case, whole-word, full/half-width matching, and ignore-punctuation / ignore-whitespace options, unified inside the Ribbon Search tab with live result updates.
- **Inline mentions, annotations & phrase library**: Link text to characters, locations, events, foreshadowing, or plans via UUID-backed mentions (surviving renames), add author notes and highlights, and insert reusable phrases via `;;` or Poppin IntelliSense.
- **Local storage, backups & export**: Works are saved locally as `.mnproj` files, with separate **autosave** and capacity-managed **auto-backup** directories. Export selected scopes as reader drafts (`.txt` / `.md`), setting sheets (`.md`), or partial project XML (`.xml`) as a single file or split ZIP. (DOCX/PDF options are reserved and currently disabled.)

### Story Planning & Worldbuilding
- **Outlines & planning**: Manage story outlines, **foreshadowing clues** (planted vs. revealed), **update plans**, and **inspiration folders**.
- **Characters, relationship graph & name generator**: Keep character profiles and interactive relationship diagrams; includes a built-in **name generator** on the welcome screen for East Asian (ZH/JP/KR) and Anglosphere (UK/US/CA/AU) names in Traditional Chinese, English, and Japanese.
- **Worldbuilding & items**: Organize hierarchical locations and track items in unique, semi-unique, or generic quantity modes with formal links to characters, locations, events, and scenes.
- **Main timeline & scene state snapshots**: Arrange multiple story tracks and events on a timeline, inspect character, location, and item states at any Tick, and jump through mini-timelines inside entity editors.
- **Writer reference tools**:
  - **Glossary**: Categorize synonyms, parts of speech, sentiment, meanings, and example sentences with import/export.
  - **Text Palettes**: Bind descriptive words to exact colors and look up nearby terms via OKLab color difference (reference only; does not color manuscript text).

### Proofreading & Revision
- **Proofreading**: Check unclosed quotes/brackets, punctuation anomalies, punctuation consistency, filler-word frequency, and line-end rules with customizable exceptions.
- **Revision tracking**: Create local baseline checkpoints, inspect diffs across manuscript lines and structured records in a side pane, and monitor additions vs. edits with a dual-ring gauge.

---

## Comfort & Offline Help

- **Three toolbar modes**: **Full** (desktop default), **Moderate** (mobile default), and **Concise** (compact icon row), selectable automatically by platform or manually.
- **Instant trilingual UI**: Full **Traditional Chinese, English, and Japanese** interface—follow the OS language or switch manually without restarting or losing editor state.
- **Offline Help Center (`F1`)**: Includes **64 topics** per language with offline search. Press `F1` for contextual help or `Shift+F1` to inspect any control.

### Common Keyboard Shortcuts

| Action | Windows / Linux | macOS |
| --- | --- | --- |
| New / Open / Save / Save As | `Ctrl+N` / `O` / `S` / `Shift+S` | `⌘N` / `O` / `S` / `⇧S` |
| Undo / Redo | `Ctrl+Z` / `Shift+Z` (or `Y`) | `⌘Z` / `⇧Z` |
| Find / Replace | `Ctrl+F` / `Ctrl+H` | `⌘F` / `⌘⌥F` |
| Module switcher | `Ctrl+Shift+M` | `⌘⇧M` |
| Jump to module | `Ctrl+0`–`9` (`0` Home, `1` Editor, `2` Chapters, `3` Outline, `4` Characters, `5` World, `6` Timeline, `7` Items, `8` Settings, `9` Help) | `⌘0`–`9` |
| Offline help / What's this? | `F1` / `Shift+F1` | `F1` / `Shift+F1` |

---

## Advanced & Optional Integrations

None of these are required for everyday offline writing. Configure them only if you need them:

- **Copilot (BYO API Key)**: Connects directly to your chosen provider. Chat is available; Ask/Plan are gated off by build flags by default, Plan is limited to read-only proposals and validation, and Agent mode is not yet available.
- **MCP read-only integration**: Lets an authorized local stdio MCP host inspect the active project (7 tools; authorization defaults to an 8-hour expiry).
- **LAN P2P sync & real-time collaboration**: Exchange encrypted snapshots or collaborate over a local network after pairing (collaboration schema `8`, project format `1.24`).

See the [guide](docs/GUIDE.md) and [API reference](docs/API.md) for limitations and security details.

---

## Getting Started

### For Writers

1. Check [GitHub Releases](https://github.com/Heyairu/MonoAshi-FE/releases) for available builds (platform verification and download availability vary; see the [guide](docs/GUIDE.md)).
2. Complete the first-run setup to pick your language, theme, toolbar mode, autosave/backup preferences, and optional default pen name.
3. Create a project and start writing—press `F1` anytime for the built-in offline help.

### For Developers (Build from Source)

The main Flutter project is in `dart_edition/` and requires Dart `^3.12.1`. The Flutter Quill dependency note in `pubspec.yaml` specifies Flutter 3.44 or later. Native Rhodanthe text analysis also requires Rust and Cargo (toolchain pinned in `dart_edition/rust/rust-toolchain.toml`).

```powershell
cd dart_edition
flutter pub get
flutter run
```

Common checks:

```powershell
flutter analyze
flutter test
```

After changing Freezed or Riverpod annotations, regenerate code with:

```powershell
dart run build_runner build --delete-conflicting-outputs
```

See the [development and verification guide](docs/GUIDE.md#10-驗證建置與發布) for additional formatting, policy, Rust, and release checks.

---

## Documentation

Current app version: `0.9.31` ｜ Project `.mnproj` XML format: `1.24`

| Document | Contents |
| --- | --- |
| [User and developer guide](docs/GUIDE.md) | Features, workflows, saving and backups, shortcuts, setup, architecture, and releases |
| [API reference](docs/API.md) | MCP, project files, Rhodanthe, the Copilot adapter, P2P, and collaboration interfaces |
| [Documentation hub](docs/README.md) | Document scope, version sources, and maintenance guidelines |
| [Reference index](docs/SOURCES.md) | Archived specifications, design documents, and release acceptance records |
| [Promotional website source](docs/index.html) | GitHub Pages source and [publishing guide](docs/WEBSITE.md) |

---

## License and Acknowledgments

The source code is licensed under the [Apache License 2.0](LICENSE.md). See also [NOTICE](NOTICE.md) and the [trademark policy](TRADEMARKS.md). Monogatari Assistant™ and its logo are trademarks of Heyairu (部屋伊琉).

The logo was inspired by ProgrammingVTuberLogos by Aikoyori on GitHub.
