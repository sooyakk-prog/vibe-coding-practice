# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This repo is a collection of small, standalone web apps for personal/classroom use (Korean UI). Each app is a **single self-contained `.html` file** that must run by double-clicking it — no server, no build step, no internet connection, no external libraries or CDNs.

There is no package.json, build tool, linter, or test framework in this repo. There is nothing to install, build, lint, or test — "running" an app means opening its `.html` file directly in a browser.

## Conventions established by existing apps (e.g. `random-presenter-picker.html`)

- **Single file only**: HTML, CSS (`<style>`), and JS (`<script>`) all live in one `.html` file. Do not split into separate `.css`/`.js` files or introduce a bundler.
- **No dependencies**: no npm packages, no CDN script/link tags, no fonts fetched over the network. Everything must work fully offline.
- **Korean, mobile-friendly UI**: interface text is in Korean; layout uses `max-width` centered containers, `clamp()` for responsive font sizes, and touch-friendly button sizing.
- **Persistence via `localStorage` only** (no backend, no files written to disk from JS), except where an app explicitly needs shared/cloud storage (see Supabase note below). Use descriptive, app-scoped key names (e.g. `presenterPicker_names`) to avoid collisions if multiple app files are opened from the same `file://` origin.
- **Styling**: colors/spacing defined as CSS custom properties in `:root` at the top of the `<style>` block, reused throughout rather than hard-coded per rule.

## Supabase integration (`random-presenter-picker.html`)

This app saves each pick to Supabase (project `presenter-picker`, table `pick_history`: `nickname`, `picked_name`, `created_at`) and reads back a public history list. It calls the PostgREST API directly via `fetch` with the `anon` key hardcoded in the `<script>` block — no Supabase JS SDK, keeping the zero-dependency rule intact. There is no login: the "nickname" is free-text stored in `localStorage`, and RLS policies grant the `anon` role open insert/select, so this table is effectively public read/write. Don't put sensitive data in it.

## Working on this repo

- When asked to build a new app, follow the same single-file, zero-dependency, offline-first pattern as the existing app rather than introducing tooling. A feature that genuinely needs shared/cloud state (like pick history) is the one accepted exception to offline-first — prefer direct `fetch` calls to a backend's REST API over adding an SDK.
- Since there's no test suite, verify changes by opening the modified `.html` file in a browser and exercising the feature manually.
