# OriON Daily Status

- Updated (UTC): **2026-12-09T20:46:42Z**
- Host: **DESKTOP-AIAN4TG**

## Run
- phase: **finished**
- notebook: `LAUNCH•EVENING`
- started: `2026-12-09T20:40:10Z`
- elapsed: **20799.4s**
- out notebook: `C:\datum-api-examples-main\OriOn\status\last_LAUNCH•EVENING_out.ipynb`
- out notebook size: `35261`

## GitHub
- strategies repo: `https://github.com/bohdan6992/OriON-strategies.git`
- strategies sha: `c957dba267ac`
- strategies updated: **True**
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
- ❌ **VWAPBounce** (8s) — Input Notebook:  C:\datum-api-examples-main\OriOn\STRATEGIES\notebooks\VWAPBounce.ipynb
Output Notebook: C:\datum-api-examples-main\OriOn\status\last_VWAPBounce_out.ipynb
C:\datum-api-examples-main\OriOn\.venv\lib\site-packages\nbformat\__init__.py:96: MissingIDFieldWarning: Cell is missing an id field, this will become a hard error in future nbformat versions. You may want to use `normalize()` on your notebooks before validations (available since nbformat 5.1.4). Previous versions of nbformat are fixing this issue transparently, and will stop doing so in the future.
  validate(nb)

Executing:   0%|          | 0/9 [00:00<?, ?cell/s]WARNING: Insecure writes have been enabled via environment variable 'JUPYTER_ALLOW_INSECURE_WRITES'! If this is not intended, remove the variable or set its value to 'False'.
Executing notebook with kernel: python3

Executing:  11%|#1        | 1/9 [00:02<00:19,  2.49s/cell]
Executing:  22%|##2       | 2/9 [00:03<00:10,  1.49s/cell]
Executing:  44%|####4     | 4/9 [00:03<00:02,  1.70cell/s]
Executing:  56%|#####5    | 5/9 [00:03<00:02,  1.87cell/s]
Executing:  56%|#####5    | 5/9 [00:04<00:03,  1.20cell/s]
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
  File "C:\datum-api-examples-main\OriOn
- ✅ **PairFlux** (5568s)
- ✅ **CLO•continuum** (1655s)
- ✅ **ARB•FADE** (7408s)
- ✅ **ARB•RIDE** (7468s)
- ✅ **OPG•fade** (1065s)
- ✅ **OPG•continuum** (1058s)
- ✅ **CLO•reversal** (1721s)
- ✅ **OPG•reversal** (1010s)
- ✅ **OPG•ride** (1063s)
- ✅ **STRETCH•FADE** (965s)
- ✅ **PullBack** (622s)
- ✅ **SectorCorr** (470s)
- ✅ **STRETCH•RIDE** (943s)
- ✅ **QUARTERLY** (454s)
- ✅ **MARKET-regime** (17s)
- ✅ **LAUNCH•MORNING** (291s)
- ✅ **LAUNCH•EVENING** (392s)
