# Reproducing the ISM Motherboard

The source baseline is [monorepo revision 1e7f6c93](https://github.com/squirelworks/international-squirrel-machines/tree/1e7f6c93bb9fa88a6060b67d5cb8532861da5914/motherboard). The standalone generator lives in `scripts/build_motherboard.py`. It consumes the shared KiCad library and Python build helpers from `international-squirrel-machines/ism-kicad-library` and `international-squirrel-machines/ism-hardware-build-tools`.

## Pins

CI pins these revisions (also usable locally):

| Repo | SHA |
|------|-----|
| `ism-kicad-library` | `03ef1296e7b5082cb1ba091fed146666599f1cbb` |
| `ism-hardware-build-tools` | `c3c0c61636a2f96c0ee50e68ff98bfe933381b8f` |
| `ism-cad-verifier` | `69b12c03051669784ef25d67d9bab177906ffdce` |

## Boards

1. Check out the pins above into `.deps/library`, `.deps/build-tools`, and (for verifier) `.deps/cad-verifier`.
2. Stage relative symlinks (absolute `$PWD` / `$GITHUB_WORKSPACE` links break KiCad Docker bind-mounts):

   ```bash
   ln -sfn .deps/library common
   ln -sfn library .deps/common
   # Overlay build-tools as scripts/ while keeping scripts/build_motherboard.py
   ln -sfn .deps/cad-verifier tools   # optional; for tools/cad_verify.py
   ```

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
