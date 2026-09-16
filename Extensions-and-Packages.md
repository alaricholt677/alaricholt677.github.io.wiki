# Extensions and Packages

The repository contains several package and extension systems.

## Mirror Reality extensions

An `.ospyohtmlapp` package is a ZIP file renamed with a custom extension. It contains a Python entry point, `opts.txt`, and optional assets.

Example package root:

```text
main.py
opts.txt
images/
data/
```

Example `opts.txt`:

```text
fullscreen=yes
rundir=.
script=main.py
```

## Voxel extension packs

Voxel packs are ZIP files installed into the expansion-pack area and described by `pack_manifest.json`.

## Emulator packages

The `emupkgs` area contains package metadata and scripts for emulator-related experiments.

## PKGS

The `PKGS` directory contains standalone browser tools and libraries, including Spudzy, media generators, WinUI experiments, encoders, and capture utilities.
