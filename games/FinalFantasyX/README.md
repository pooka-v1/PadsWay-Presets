# Final Fantasy X

Profile for **Final Fantasy X**.

## Bindings

| Input | Action | Type |
|---|---|---|
| LP (left paddle) | `BanishingBlade` — celestial weapon combo | macro |
| R3 (right stick click) | `LuluOverdrive` — full analog spin sequence | macro |
| RP (right paddle) | `LightningBot` — auto Lightning dodge | bot |
| D-pad | passthrough remap (up/down/left/right) | — |

## Dependencies

- **Macros**: `BanishingBlade`, `LuluOverdrive` — included in `macros.json`.
- **Bot**: `LightningBot.dll` must be present in `PadsWay\data\bots\`. Without it, the RP
  binding does nothing (the rest of the profile still works).

## Install

See the [repo README](../../README.md). Copy `FinalFantasyX.json` to `data/profiles/`,
merge `macros.json` into `data/macros.json`.
