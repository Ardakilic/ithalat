# AGENTS.md — ithalat

Parametric 3D-printed wrist rest with Azoteq TPS65 I2C trackpad for the Yakamoz 50-key keyboard (RPi Pico + QMK).
Status: design stage — 506 geometry checks pass, firmware compiles + sim-tested, no full real build documented.

## What it is

- Rest sits flush to Yakamoz front (11.8mm), drops to 6.5mm front. Pocket for 65x49mm TPS65 + optional 1.1mm glass overlay.
- Two rests: `glass` / `bare`. Three tops: `rigid`, `TPU insert` (5–9mm TPU + PETG base), `thin TPU insert` (2–5mm TPU + own base).
- Two connectors, same rest/wiring/firmware: 5-pin magnetic pogo (default, breakaway) or USB-C breakout pair + Schottky diode (cheap, labeled NOT USB).
- Dock clips into SW44/SW43 switch cutouts. No case mod. Cable runs under OLED cover.
- QMK `ithalat` keymap in `firmware/`: TPS65 via `azoteq_iqs5xx` on OLED I2C bus (GP2/GP3), tap/scroll/drag, hot-plug re-detect ~1.3s, `Pad: on/--` on OLED.

## Source of truth

- `config.py` is the only source of truth. Every dimension in mm/deg. Frames documented at top of file. `DERIVED` table recomputed after overrides.
- Nothing mechanical is modelled by hand. Hand-edit: `config.py`, `generate.py`, `geometry/*.py`, `tools/*.py`, `preview/template.html` (has `@PLACEHOLDERS@`, never open directly), `firmware/qmk_userspace/.../ithalat/{keymap.c,config.h,rules.mk}`, docs/`wiring.md`/`README.md`, `Makefile`/`Dockerfile`/`requirements.txt`/`pages.yml`.
- Never edit generated outputs — regenerate them: `stl/ithalat-*.stl` (13 files, print orientation), `build/manifest.json`, `preview/index.html`, `build/artifact.html`, `firmware/build/yakamoz_ithalat.uf2`, `_site/`.

## What generates what (all programmatic)

- `generate.py` → `stl/ithalat-*.stl` + `build/manifest.json`. CLI: `--height/--depth/--width/--glass-t/--connector/--no-ballast/--no-dock`, plus `--set NAME=VALUE` (Python literal) for any `config.py` constant.
- `geometry/rest.py`: outline, C1 top, pocket, cable, underside. `geometry/dock.py`: pogo/JST docks. `geometry/usbc.py`: USB-C dock + retainer + grip. `geometry/plug.py`: pigtail plug envelope + cable route. `geometry/connectors.py`: connector variants/pinouts. `geometry/tpu.py` / `tpu_thin.py`: optional TPU tops. `geometry/common.py`, `text.py`, `cfg.py`: helpers, engraving, config loading.
- `tools/verify.py`: self-test on meshes (ray casts, slices, point-in-solid, signed distances). Exits 1 on failure. Must use same `GEN_ARGS` as generate.
- `tools/build_preview.py` + `preview/template.html` → `preview/index.html` (standalone three.js r170 via CDN) + `build/artifact.html` fragment.
- `Makefile` → `make site` assembles `_site/` (`index.html` + `stl/` + `.nojekyll`).

## How to build (Docker only)

Requires Docker + make. Nothing installed on host. Image runs as your uid:gid.

```sh
make all        # image -> generate -> verify -> preview
make generate verify GEN_ARGS="--glass-t 0.7"
make preview
make site       # _site/ for Pages; run make all first
make shell      # debug shell in image
make clean / distclean
```

- Pinned toolchain: `Dockerfile` (python:3.14-slim) + `requirements.txt` (numpy/shapely/trimesh/manifold/matplotlib/rtree/scipy/networkx). Byte-identical STLs per CPU arch; arm64 vs x86_64 may re-split a few triangles (same geometry).
- Regenerate defaults before commit: `make generate verify preview` with no `GEN_ARGS`. Commit `stl/` + `preview/index.html` together.

## GitHub Actions / Pages

- `.github/workflows/pages.yml` (only workflow): on push to `main` + manual dispatch. Runs `make image`, `make generate verify preview site`, uploads `_site/` to GitHub Pages. If `verify` fails, nothing deploys. `checkout@v7` + `configure-pages@v6` + `upload-pages-artifact@v5` + `deploy-pages@v5`.
- Pages source is the Actions artifact, not a branch/`docs/`/`_site/`. `_site/` (`index.html` + `stl/*.stl` + `.nojekyll`) and `build/` (`manifest.json`, `artifact.html`) are gitignored scratch. Jekyll disabled via `.nojekyll`.
- Live at https://ardakilic.github.io/ithalat/ — 4 combos (glass/bare × pogo/usbc) × 3 tops. Job summary flags diffs vs committed files and untracked generated files.
- Offline copy: `preview/index.html` committed; needs internet (CDN three.js/fonts) + WebGL.

## Firmware (`firmware/` — GPL-2.0-or-later, not MIT)

- Stock Yakamoz `default` keymap + trackpad. Pinned QMK + `ozkan/Yakamoz-qmk@d6b6212`. Same image works without pad.
- `firmware/build/yakamoz_ithalat.uf2` prebuilt + committed. `./build.sh` (Docker `ghcr.io/qmk/qmk_cli`), `./test.sh` (sim tests, run after build).
- Details: `firmware/README.md`. Signals: SDA GP2, SCL GP3, 3V3 Pico 3V3(OUT) pin 36 (never 5V), GND, RDY optional GP15. USB-C has no RDY, diode-protected.

## Docs / wiring

- `wiring.md` (steps 1/2a/2b/3/4 + beep-test), `docs/wiring-details.md`, `docs/wiring.svg`, `docs/wiring-usbc.svg`, `docs/bom.md`, `docs/where-to-buy.md`, `docs/reference.md` (design/verification/config/printing/troubleshooting), `docs/preview.png` (README screenshot, not regenerated).
- Safety: never plug USB-C halves into real USB; 3.3V only; solder unplugged; non-conductive filament only (no CF/metal/ESD TPU); magnets pick up debris.

## Rules for agents

- Change `config.py` + `geometry/*.py`, never outputs. Keep `REST_*` / `TP_*` / `DOCK_*` / `USBC_*` / `TPU_*` naming.
- Always pass same `GEN_ARGS` to `generate` and `verify`. Unknown `--set` names are rejected — check `docs/reference.md#configuration-reference`.
- `TPU_ENABLED=False` = rigid only; `TPU_THIN_ENABLED=False` = no thin top. Thin base ≠ TPU base, not interchangeable.
- USB-C boards vary by seller — measure `USBC_*` values before printing. Grip floats over rest (`USBC_GRIP_MIN_FLOAT`).
- Keep support-free printing (no supports), print orientation as exported (rest bottom-down, docks upside-down).
- License: MIT covers generator/STLs/docs/preview; `firmware/` stays GPL-2.0-or-later; Yakamoz itself CC BY-NC 4.0.
