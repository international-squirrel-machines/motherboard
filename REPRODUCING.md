# Reproducing the ISM Motherboard

The source baseline is [monorepo revision 1e7f6c93](https://github.com/squirelworks/international-squirrel-machines/tree/1e7f6c93bb9fa88a6060b67d5cb8532861da5914/motherboard). The standalone generator lives in `scripts/build_motherboard.py`. It consumes the shared KiCad library and Python build helpers from `international-squirrel-machines/ism-kicad-library` and `international-squirrel-machines/ism-hardware-build-tools`.

## Boards

1. Check out `ism-kicad-library` and `ism-hardware-build-tools` (current `main`, or the revisions this repo last pinned).
2. Symlink or place the shared KiCad library so `common/kicad` resolves, and put the build-tools `scripts/` (including `ism_hw/`) on `PYTHONPATH`.
3. Run `python3 scripts/build_motherboard.py` with KiCad 8 / `kicad-cli` available.
4. Confirm ERC 0 / DRC 0 and review `fab/` outputs.

## Firmware

```bash
cd firmware
mkdir -p build && cd build && cmake .. && make -j
# copy ism_motherboard.uf2 to RPI-RP2
```

## Mechanical

```bash
cd shell && ./export.sh
```

The mechanical export preserves the source STL geometry and the source's STEP placeholders.
