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

Source: verified v15 evaluation summary, MongoDB Community 9.0.9,
isolated single-node replica set. Previous held-out figures are
labelled as previous on the page.

- H1 retrying attacker: 84.5% median saved (previous held-out:
  10.31%).
- H3 parallel delete: 75.3% median saved (previous: 0.00% median).
- H4 maintenance-imitation: 28% median saved (previous: 36.00%).
  This regression is stated on the page.
- Declared benign false positives: 0/60. Undeclared throttle false
  positives 10/60, halved from 20/60. Escalation false positives
  0/60.
- Classifier: 72/73 checks passed.
- Adaptive-lock legitimate-write downtime: 0.77 s (previous
  write-lock median: 9.623 s).
- Kill probe: narrow watcher with killAnySession interrupted 30/30,
  0 legitimate sessions killed. Without killAnySession: 0/30.
- Previous pooled held-out H1 to H5 vs binary rule: +7.82 points,
  95% CI [+6.97, +8.70], Holm p=0.0024, 240 pairs. Vs detect-only:
  +10.36. No pooled v15 figure is claimed.

Failures, stated plainly:

- H2 note-first drops: 0% prevented in v15.
- H5 rename-then-drop: 0% prevented in v15.
- H6 dropdb: 0% prevented. Restore recovered 26,500 documents in
  48/48 runs in 763 ms.
- Isolate rung never fired in the previous downtime trials: peak
  median score 81.56, below the 85 threshold.
- CPU caveat: the v15 filter does not cut mongod CPU. Previous
  steady overhead was +26.72% median mongod CPU, watcher on vs off,
  throughput held at 999.99 ops/s both ways.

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
