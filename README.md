# inpax-embedded

C port of the INPA (IPO) script runtime for small targets: the MK4 nav unit (OS-9000/MIPS, through navx-apps),
ESP32, and the browser (WASM, through [PROBE](https://github.com/emdzej/probe)).

**Canonical C source of the IPO VM.** PROBE uses this repo as a git submodule (`probe/native/inpa`). Make C core
changes here, once. Agent rules and target limits: `AGENTS.md`; VM notes: `docs/`.

```bash
git submodule update --init      # deps/ediabasx-embedded
cmake -S . -B build && cmake --build build && ctest --test-dir build
```

The `probe_inpa` handle (`include/probe/inpa.h`, `src/probe_inpa.c`) shares `probe/status.h` and `probe/results.h`
with the BEST/2 VM in [ediabasx-embedded](https://github.com/emdzej/ediabasx-embedded), a git submodule at
`deps/ediabasx-embedded`. `-DEDIABASX_DIR=...` overrides it; without a checkout the core builds without the handle.

## License

[GNU AGPL-3.0](LICENSE), with the attribution terms in [NOTICE.md](NOTICE.md). A commercial licence is available
for use the AGPL does not suit: see [COMMERCIAL.md](COMMERCIAL.md).

---

Designed and built in Poland by [Michał Jaskólski](https://emdzej.pl)
