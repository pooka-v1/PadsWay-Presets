# PadsWay-Presets

Ready-made **game presets** for [PadsWay](https://github.com/pooka-v1/PadsWay).

A *preset* describes what your **virtual pad** does in a specific game: a per-game
**profile** plus the **macros** that profile uses. This repo is *not* about your physical
controller — that is `controllers.json`, which stays inside the app.

> 🇪🇸 Versión en español: [README.es.md](README.es.md)

---

## What's in a preset

Each game lives in its own self-contained folder under `games/`:

```
games/
└── FinalFantasyX/
    ├── FinalFantasyX.json   ← the profile        → goes to data/profiles/
    ├── macros.json          ← only the macros it uses → merge into data/macros.json
    └── README.md            ← what it does, recommended controller
```

Profiles reference macros **by name**, so the folder bundles exactly the macros that
profile needs. You never have to figure out which ones to grab.

---

## How to install a preset

1. Copy the profile file (e.g. `FinalFantasyX.json`) into `PadsWay\data\profiles\`.
2. Open the preset's `macros.json` and paste its entries into `PadsWay\data\macros.json`.
   (It's a flat `"Name": "definition"` dictionary — just add the lines you don't have yet.)
3. Restart PadsWay if it was running, then select the profile in the UI.

Some presets also rely on a **bot** (a `.dll`). If a preset's README mentions one, you need
that bot in `PadsWay\data\bots\` for the binding to work.

---

## Macro naming convention

PadsWay's `macros.json` is a single **global namespace**. To avoid collisions when mixing
presets:

- **Game-specific** macros are prefixed with the game (`MonsterHunterStoriesCharge`).
- **Common/reusable** macros keep a plain name (`MacroPress`).

Follow this when contributing.

---

## Contributing

Add a folder under `games/<YourGame>/` with the three files above. Keep macro names unique
per the convention. PRs welcome.

---

## License

[MIT](LICENSE) © 2026 pooka-v1 — same as [PadsWay](https://github.com/pooka-v1/PadsWay).
