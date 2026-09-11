# results

This is where B3GET writes its output. `path-to-experiment` defaults to `../results/`
(relative to `code/B3GET.nlogox`), so the model writes `metafile.csv` and all simulation
output here.

**This directory must exist for the model to run.** NetLogo's `csv:to-file` cannot create a
file inside a directory that doesn't exist, so a missing `results/` folder makes `setup` fail
with:

```
Extension exception: Couldn't create file: .../results/metafile.csv
error while observer running CSV:TO-FILE
  called by procedure UPDATE-METAFILE
  called by procedure IMPORT-POPULATION
```

The actual output files here are gitignored (see `.gitignore`: `metafile.csv`,
`/results/dev/*`, `/results/BYTE/*`, `/results/ProtoPan/*`), which is why this README is
tracked — without a tracked file, git wouldn't recreate the empty directory on clone and every
fresh clone would fail on `setup`.

Some analysis setups in `analysis.nls` write to subfolders that also have to exist first:
`results/thesis/`, `results/ProtoPan/`. Create those before running those specific setups.
