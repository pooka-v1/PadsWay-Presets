# PadsWay-Presets

**Presets de juego** listos para usar con [PadsWay](https://github.com/pooka-v1/PadsWay).

Un *preset* describe qué hace tu **mando virtual** en un juego concreto: un **perfil** por
juego más las **macros** que ese perfil usa. Este repo *no* trata de tu mando físico —
eso es `controllers.json`, que vive dentro de la aplicación.

> 🇬🇧 English version: [README.md](README.md)

---

## Qué contiene un preset

Cada juego vive en su propia carpeta autocontenida dentro de `games/`:

```
games/
└── FinalFantasyX/
    ├── FinalFantasyX.json   ← el perfil          → va a data/profiles/
    ├── macros.json          ← solo las macros que usa → se fusiona en data/macros.json
    └── README.md            ← qué hace, mando recomendado
```

Los perfiles referencian las macros **por nombre**, así que la carpeta incluye justo las
macros que ese perfil necesita. Nunca tienes que adivinar cuáles te hacen falta.

---

## Cómo instalar un preset

1. Copia el fichero de perfil (p. ej. `FinalFantasyX.json`) en `PadsWay\data\profiles\`.
2. Abre el `macros.json` del preset y pega sus entradas en `PadsWay\data\macros.json`.
   (Es un diccionario plano `"Nombre": "definición"` — solo añade las líneas que no tengas.)
3. Reinicia PadsWay si estaba abierto y selecciona el perfil en la UI.

Algunos presets también dependen de un **bot** (un `.dll`). Si el README de un preset lo
menciona, necesitas ese bot en `PadsWay\data\bots\` para que el binding funcione.

---

## Convención de nombres de macros

El `macros.json` de PadsWay es un único **namespace global**. Para evitar colisiones al
mezclar presets:

- Las macros **específicas de un juego** llevan prefijo del juego (`MonsterHunterStoriesCharge`).
- Las macros **comunes/reutilizables** mantienen un nombre plano (`MacroPress`).

Sigue esta convención al contribuir.

---

## Contribuir

Añade una carpeta en `games/<TuJuego>/` con los tres ficheros de arriba. Mantén los nombres
de macro únicos según la convención. Se aceptan PRs.

---

## Licencia

[MIT](LICENSE) © 2026 pooka-v1 — la misma que [PadsWay](https://github.com/pooka-v1/PadsWay).
