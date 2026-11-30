# OriON Daily Status

- Updated (UTC): **2026-11-30T13:10:26Z**
- Host: **DESKTOP-AIAN4TG**

## Run
- phase: **finished**
- notebook: `PairFlux`
- started: `2026-11-28T17:28:53Z`
- elapsed: **166224.1s**
- out notebook: `C:\datum-api-examples-main\OriOn\status\last_PairFlux_out.ipynb`
- out notebook size: `210615`

## GitHub
- strategies repo: `https://github.com/bohdan6992/OriON-strategies.git`
- strategies sha: `493b8254ed43`
- strategies updated: **False**
- results repo: `https://github.com/bohdan6992/OriON-stats.git`
- results layout: `root`
- results subdir: ``

## Datum API
- ok: **True**
- config: `C:\datum-api-examples-main\datum_api_config.json`
- credentials: `C:\datum-api-examples-main\datum_api_credentials.json`
- staged config: `C:\datum-api-examples-main\OriOn\datum_api_config.json`
- staged credentials: `C:\datum-api-examples-main\OriOn\datum_api_credentials.json`

## CRACEN
- ok: **True**
- final: `C:\datum-api-examples-main\OriOn\CRACEN\final.parquet`

## Strategies
- ❌ **VWAPBounce** (5s) — Input Notebook:  C:\datum-api-examples-main\OriOn\STRATEGIES\notebooks\VWAPBounce.ipynb
Output Notebook: C:\datum-api-examples-main\OriOn\status\last_VWAPBounce_out.ipynb
C:\datum-api-examples-main\OriOn\.venv\lib\site-packages\nbformat\__init__.py:96: MissingIDFieldWarning: Cell is missing an id field, this will become a hard error in future nbformat versions. You may want to use `normalize()` on your notebooks before validations (available since nbformat 5.1.4). Previous versions of nbformat are fixing this issue transparently, and will stop doing so in the future.
  validate(nb)

Executing:   0%|          | 0/9 [00:00<?, ?cell/s]WARNING: Insecure writes have been enabled via environment variable 'JUPYTER_ALLOW_INSECURE_WRITES'! If this is not intended, remove the variable or set its value to 'False'.
Executing notebook with kernel: python3

Executing:  11%|#1        | 1/9 [00:01<00:15,  1.92s/cell]
Executing:  22%|##2       | 2/9 [00:02<00:08,  1.26s/cell]
Executing:  56%|#####5    | 5/9 [00:03<00:01,  2.05cell/s]
Executing:  56%|#####5    | 5/9 [00:03<00:02,  1.43cell/s]
Traceback (most recent call last):
  File "C:\Program Files\Python38\lib\runpy.py", line 194, in _run_module_as_main
    return _run_code(code, main_globals, None,
  File "C:\Program Files\Python38\lib\runpy.py", line 87, in _run_code
    exec(code, run_globals)
  File "C:\datum-api-examples-main\OriOn\.venv\lib\site-packages\papermill\__main__.py", line 4, in <module>
    papermill()
  File "C:\datum-api-examples-main\OriOn\.venv\lib\site-packages\click\core.py", line 1161, in __call__
    return self.main(*args, **kwargs)
  File "C:\datum-api-examples-main\OriOn\.venv\lib\site-packages\click\core.py", line 1082, in main
    rv = self.invoke(ctx)
  File "C:\datum-api-examples-main\OriOn\.venv\lib\site-packages\click\core.py", line 1443, in invoke
    return ctx.invoke(self.callback, **ctx.params)
  File "C:\datum-api-examples-main\OriOn\.venv\lib\site-packages\click\core.py", line 788, in invok
- ✅ **ARB•FADE** (155848s)
- ❌ **CLO•reversal** — skipped: time budget 18.0 h exceeded
- ❌ **CLO•continuum** — skipped: time budget 18.0 h exceeded
- ❌ **OPG•fade** — skipped: time budget 18.0 h exceeded
- ❌ **OPG•continuum** — skipped: time budget 18.0 h exceeded
- ❌ **OPG•ride** — skipped: time budget 18.0 h exceeded
- ❌ **OPG•reversal** — skipped: time budget 18.0 h exceeded
- ❌ **STRETCH•RIDE** — skipped: time budget 18.0 h exceeded
- ❌ **STRETCH•FADE** — skipped: time budget 18.0 h exceeded
- ❌ **PullBack** — skipped: time budget 18.0 h exceeded
- ❌ **LAUNCH•EVENING** — skipped: time budget 18.0 h exceeded
- ❌ **SectorCorr** — skipped: time budget 18.0 h exceeded
- ❌ **QUARTERLY** — skipped: time budget 18.0 h exceeded
- ❌ **LAUNCH•MORNING** — skipped: time budget 18.0 h exceeded
- ❌ **MARKET-regime** — skipped: time budget 18.0 h exceeded
- ✅ **ARB•RIDE** (155916s)
- ✅ **PairFlux** (157294s)
