# 🌿 EcoLens: Green Code Analyzer

**Find the line of code that's burning energy, using costs measured on *your* machine, then prove the fix works by running it.**

**▶ [Try the live demo](https://akshaya-codes.github.io/ecolens/)**: edit code in the browser and watch the energy map update, using a profile measured on an Apple M2. Measuring your own hardware needs the local install below.

Most code-energy estimators multiply operation counts by a fixed table of costs that says little about the hardware the code actually runs on. EcoLens calibrates those costs on your own CPU, prices every line of a program, suggests rewrites, and then compiles and runs the before and after versions to check whether the predicted saving is real.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![C](https://img.shields.io/badge/C-micro--benchmarks-A8B9CC?logo=c&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Tests](https://img.shields.io/badge/tests-28_passing-brightgreen)

![EcoLens editor and analysis](docs/hero.jpg)

## How it works

```
 ┌────────────┐    ┌──────────────────┐    ┌─────────────────┐    ┌─────────────────────┐
 │ 1 Calibrate│ ─► │ 2 Static analysis│ ─► │ 3 Suggest fixes │ ─► │ 4 Measure for real  │
 │ C kernels  │    │ parse, count ops │    │ strength reduce,│    │ compile both to C,  │
 │ → pJ / op  │    │ per line, price  │    │ hoist, fuse,    │    │ run 5× interleaved, │
 │ + mem curve│    │ with the profile │    │ dead code, reuse│    │ compare medians     │
 └────────────┘    └──────────────────┘    └─────────────────┘    └─────────────────────┘
   backend            browser                 browser                backend
```

1. **Calibrate.** Tight C loops (32 ops per iteration) measure add, and, shift, multiply, divide, modulo, register move, L1 load and loop overhead. Each cost is a *paired difference* against a baseline chain from the same repetition, so clock and thermal drift cancel out. Memory is a measured **curve** (8 KB → 256 MB, sequential and random), not a simple L1-or-DRAM switch. The result is stored in `data/profile.json` in picojoules.
2. **Analyse.** The browser parses a small C-like language, counts operations on each line and prices them with the profile, producing an energy map and a per-category breakdown.
3. **Suggest.** Each candidate rewrite is applied *on its own* and the program is re-analysed, so overlapping fixes are never counted twice. Rewrites that change semantics (such as `x / 4 → x >> 2` for negative `x`) are flagged **review required**.
4. **Verify.** The before and after ASTs are validated against a strict whitelist, translated to C, compiled at `-O0` and run about 0.4 s × 5 times, alternating so drift hits both. The two versions' return values are compared as a smoke test.

## Results

Demo program: two loops over 65,536-element arrays. One line, `s = s + a[j] / 4 + a[j] % 8;`, dominates.

| | Intel Core (Windows 11) | Apple M2 (macOS) |
|---|---:|---:|
| Divide vs add (measured) | **32.3×** | **7.1×** |
| Modulo vs add (measured) | 32.5× | 9.7× |
| Hottest line's share of energy | 79% | 51% |
| Model-predicted saving (all fixes) | 84.9% | 66.0% |
| **Measured saving** | **70.8%** | **68.3%** (68.2–68.4, 4 runs) |
| Same return value before/after | ✓ | ✓ |

Neither machine exposes RAPL, so both savings come from measured run time (energy = time × assumed watts). The percentage saving doesn't depend on the wattage chosen, but it is a run-time measurement, not a reading from an energy counter.

The same code has very different hot spots on different CPUs. Integer division is about 32× an add on the Intel machine but only about 7× on Apple Silicon. That is exactly why EcoLens calibrates per machine instead of using a fixed table. On both machines, the measured saving confirms that the rewrites help, while the gap between predicted and measured savings shows why every estimate should be checked with a real run.

<p align="center">
  <img src="docs/map.jpg" width="49%" alt="Line-by-line energy map">
  <img src="docs/measure.jpg" width="49%" alt="Measured before/after energy">
</p>

## Quick start

Requirements: Python 3.10+ and `gcc` or `clang` (Linux: `apt install build-essential`; macOS: `xcode-select --install`; Windows: MinGW-w64 or WSL).

```bash
pip install -r requirements.txt
python scripts/calibrate.py --quick         # ~30 s; drop --quick for a full run (a few minutes)
python -m uvicorn backend.app:app --port 8000
# open http://localhost:8000 → Load Demo → Measure on this machine
```

You can also skip the command line and press **Calibrate** in the browser the first time. For steadier numbers, close other programs and plug in AC power. The UI warns if repetitions disagree by more than 10%.

### Where the joules come from

| Machine | Energy source | Notes |
|---|---|---|
| Linux, Intel/AMD, run as root | **RAPL package + DRAM counters** | Real energy. Since Linux 5.10 this needs `sudo` or `sudo chmod -R a+r /sys/class/powercap`. |
| Windows, macOS, VMs, WSL, Apple Silicon | **time × watts** | Energy = measured run time × an assumed CPU power (`--watts 15`, or the box in the UI). The *ratios* between operations are measured; the absolute scale depends on that wattage, and the UI says so. |

## API

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | RAPL available? Compiler found? Profile present? |
| `GET /api/profile` | The measured profile (404 until calibrated) |
| `POST /api/calibrate` `{quick, reps, target_seconds, watts}` → 202 | Starts calibration in the background |
| `GET /api/calibrate/status` | `{state, progress, message, error}` |
| `POST /api/measure` `{before, after?, reps, target_seconds}` | Compiles and runs both versions, returning measured energy, the saving and a same-result check |

Calibration and measurement never overlap: a measurement during calibration gets a `409`, because parallel runs would corrupt each other's readings.

## Project structure

```
├── backend/
│   ├── app.py              FastAPI endpoints; also serves the frontend
│   ├── calibrate/          native/kernels.c (micro-benchmarks), energy.py (RAPL, compiler detection),
│   │                       runner.py, fit.py (paired differences, noise checks), profile.py
│   ├── measure/            codegen.py (validated AST → C), service.py (compile, run, aggregate)
│   └── tests/              pytest suite
├── frontend/index.html     parser, static cost model, fix suggestions and all result cards
├── scripts/calibrate.py    command-line calibration (--quick, --watts)
└── data/                   profile.json is written here (git-ignored: each machine calibrates itself)
```

## Tests

```bash
python -m pytest              # 27 fast tests (the measurement tests need gcc/clang)
RUN_SLOW=1 python -m pytest   # adds an end-to-end quick calibration through the API (~30 s)
```

GitHub Actions runs the suite on Ubuntu with Python 3.12 on every push and pull request.

## Limitations

- **Per-line figures are static.** Loops with non-constant bounds are assumed to run 1,000 times, and an access counts as sequential only if its index is the loop variable ± a constant. Only the whole-program figure can be checked against hardware.
- **"Same value" is a smoke test, not a proof.** It compares one returned integer. `/` and `%` follow C's truncating semantics, so `x / 4 → x >> 2` differs for negative `x`.
- **Integer only.** Calibration uses 64-bit integer kernels; floating point and SIMD are not modelled (the mini-language has neither).
- **Unoptimised builds.** Everything compiles at `-O0` on purpose: an optimising compiler would already make many of these rewrites itself, leaving nothing to measure.
- **Local use only.** `/api/measure` compiles and runs code generated from a strictly validated AST, with memory and CPU limits where the OS allows, but it is not a sandbox. Don't expose it publicly.

## Future work

Real RAPL measurements on Linux, floating-point kernels, and testing rewrites against negative inputs before suggesting them.

## Team

Built as a university project on energy-aware compilation by:

- **Akshaya Rajan** ([@akshaya-codes](https://github.com/akshaya-codes))
- **Lavanya R**
- **T Srividya**
