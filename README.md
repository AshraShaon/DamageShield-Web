# DamageShield website

Product website for **DamageShield**: real-time damage-aware detection
and graded containment of ransomware attacks on MongoDB, evaluated in
an isolated lab.

Built for Ashraful Islam Shaon's DIU final-year project.

## What is here

- `index.html`: single-page site with hero, how it works, Live Lab,
  held-out results, honest limits, docs and footer.
- `styles.css`: black and white design, True Blue `#2C92E5` and
  Magenta Pink `#ED1F9E` accents.
- `lab.js`: the Live Lab, an in-browser simulation of the scoring and
  containment logic against a simulated seeded shop database
  (26,500 docs), calibrated to the development-shape medians. It is
  not a live MongoDB server and not the Python engine. The page says
  so, and the held-out shapes are reported on the page, not simulated.

## Verified numbers on the page

Source: empirical results summary, 26 December 2026 evaluation package,
MongoDB Community 9.0.9, isolated single-node replica set.

- H4 maintenance-imitation: 36.00% median saved, n=48. Frozen binary
  and rate-limit baselines saved 0.00%.
- Declared benign false positives: 0/60. Undeclared throttle false
  positives 20/60, escalation 0/60.
- Kill probe: narrow watcher with killAnySession interrupted 30/30,
  0 legitimate sessions killed. Without killAnySession: 0/30.
- Pooled held-out H1 to H5 vs binary rule: +7.82 points, 95% CI
  [+6.97, +8.70], Holm p=0.0024, 240 pairs. Vs detect-only: +10.36.

Failures, stated plainly:

- H2 note-first drops: 0.00% saved, 48/48 zero-save runs.
- H5 rename-then-drop: 0.00% saved, 48/48 zero-save runs.
- H3 four-parallel delete: 0.00% median saved, 3.06% mean.
- Isolate rung never fired in downtime trials: peak median score
  81.56, below the 85 threshold.
- Steady overhead: +26.72% median mongod CPU, watcher on vs off.
  Throughput held at 999.99 ops/s both ways.
- Write-lock legitimate-write downtime: 9.623 s median blocked wall
  time. Watch, throttle and revoke measured 0.000 s.

No invented prices or tiers. This is a research product, not a store.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

No build step, no framework, no dependencies.

## Headless self-test

```sh
node -e "const {simulate}=require('./lab.js'); for (const s of ['fast_drop','fast_delete','slow_delete','sustained','interleaved','dropdb']) console.log(s, simulate(s,'graded',1001).result.savedPct);"
```

Or open `index.html?autotest=1`.

## Deploy

Cloudflare Pages, project `damageshield`, static files only
(`index.html`, `lab.js`, `styles.css`):

```sh
export PATH=$HOME/workspace/.npm-global/bin:$PATH
wrangler pages deploy <dir> --project-name damageshield --branch main
```

Live: https://damageshield.pages.dev
