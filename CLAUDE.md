# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The whole repository is one file: `index.html` (~1.8 MB, ~1,570 lines). It is a self-contained, offline slide deck in Armenian (`lang="hy"`): an 11th-grade geometry project on the roof geometry of the domes of Etchmiadzin Cathedral (modelled as a regular 12-sided pyramid) and Tegher's Surb Astvatsatsin church (modelled as a cone). There is no build step, package manager, linter or test suite. All assets (fonts, Three.js, animations) are inlined so the file works from `file://` with no network.

- **Run:** `open index.html` (macOS). Append `#N` to the URL to open slide N (1-based). Keys: →/Space/click for next, ← for previous, `N` for speaker notes, `F` for fullscreen, `?` for help.
- **Reading the file:** many lines are enormous (base64 fonts on lines 8–17 are 11–17 KB each, the inlined Three.js is about 600 KB on one line, and `EMBEDS`/`NOTES`/`MODEL` are 13–45 KB lines). Don't read the whole file. Use `grep -n … | cut -c1-200` to find things, then `sed -n 'A,Bp' index.html | cut -c1-400` or `Read` with offset/limit on the slide markup (lines ~254–1446).

## File layout (top to bottom)

1. `<style>`: base64 `@font-face` blocks (Noto Sans/Serif Armenian), then the player's base CSS (`#stage`, `section.on`), then **deck styles** (CSS variables in `:root` and a class vocabulary), then **player chrome** (`#hud`, `#bar`, `#notes`, `#help`, `#model`).
2. `<div id="stage">`: one `<section id="…">` per slide, 41 in all. Their DOM order is the slide order.
3. Player chrome markup (`#bar`, `#hud`, `#notes`, `#help`, `#model`).
4. `<script type="text/plain" id="three-src">`: minified Three.js r128, kept as inert text.
5. The player `<script>` (an IIFE), which defines `FONTCSS`, `EMBEDS`, `NOTES` and `MODEL`, then the navigation logic.

## How the player works

- **Scaling:** every slide is a fixed 1920×1080 canvas. `fit()` scales and letterboxes `#stage` to the window, so lay slides out in absolute 1920×1080 pixels.
- **Navigation:** `go(i)` toggles the `.on` class (opacity fade), updates the counter and progress bar, puts `NOTES[i]` in the notes panel and writes `#i+1` to the URL hash.
- **Speaker notes are stored twice.** Each section ends with a hidden `<aside>` (`display:none`), and the `NOTES` JS array holds the same text in the same order. Only `NOTES` is shown. When you edit, add, remove or reorder a slide's notes, change both and keep their order matched to the sections. Notes use `[անուն]` as a placeholder for the presenter's name.
- **Animated embeds:** `<div class="embed-host" data-embed="K">` is filled with a sandboxed (`allow-scripts`) iframe whose `srcdoc` is `FONTCSS` + `EMBEDS[K]`, created when the slide is entered and removed 500 ms after it is left. `window.__SCALE` is passed in for canvas resolution. `EMBEDS` currently has 2 entries (the pyramid net on slide `etchnet` and the cone net on slide `tegnet`). Each is a JSON-escaped HTML string with a `<canvas id="c">` animation.
- **3D model:** clicking an `<a data-model="1">` link (on slide `etchnet`) opens a full-screen sandboxed iframe. It is built from `MODEL` (a complete HTML document, JSON-escaped) by replacing its `<!--THREE-->` placeholder with the contents of `#three-src` and inserting `FONTCSS` before `</head>`.
- Clicks on the stage go back in the left 25% of the window and forward elsewhere. Touch swipes also navigate.

## Editing conventions

- **Fonts are stored twice too:** in the `<style>` `@font-face` rules and in the `FONTCSS` string, which iframes need because they don't inherit fonts. Change both if fonts change.
- To change `EMBEDS` or `MODEL`, decode the string, edit it, and re-encode it. Hand-editing escaped strings (`\n`, `\"`, `<\/script>`) is error-prone. A Python round-trip works: `json.loads` the array or string literal, edit it, then `json.dumps(..., ensure_ascii=False)`. Inside the script, any `</script>` in a string must remain `<\/script>`.
- **Section variants:** default (paper background), `.alt` (tuff), `.dark`, `.accent` and `.divider` (part title pages using `.div-num`, `.div-rule`, `.div-sub`). Text classes have suffixed versions for dark backgrounds, for example `body` / `body-dk` / `body-w` / `body-acc`, `small-*`, `eyebrow-lt`/`eyebrow-acc` and `label-lt`. Use the CSS variables (`--ink`, `--paper`, `--rust`, `--deep`, `--blue`, …) rather than new hex colours.
- Content slides end with `<div class="foot"><p class="foot-t">…</p><p class="pnum"></p></div>`. Page numbers come from a CSS counter (`counter-increment:page` on `section`), so they renumber themselves.
- `<x-shape kind="arrow-right|rounded">` is a small custom element styled only by CSS (no JS).
- All user-facing text is Armenian. Keep new text in Armenian and use the Armenian full stop `։` (not `:`).

## Sanity check after edits

```sh
python3 - <<'EOF'
import re, json, html
s = open('index.html', encoding='utf-8').read()
notes = json.loads(re.search(r'var NOTES=(\[.*?\]);\n', s, re.S).group(1))
asides = [html.unescape(a).strip() for a in re.findall(r'<aside>(.*?)</aside>', s, re.S)]
embeds = json.loads(re.search(r'var EMBEDS=(\[.*?\]);\n', s, re.S).group(1))
hosts = sorted({int(k) for k in re.findall(r'data-embed="(\d+)"', s)})
print('sections', s.count('<section '), 'asides', len(asides), 'notes', len(notes))
print('notes match asides:', asides == [n.strip() for n in notes])
print('embed hosts', hosts, 'embeds', len(embeds))
EOF
```
