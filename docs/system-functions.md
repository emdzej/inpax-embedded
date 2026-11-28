# System functions

`CALL 0x81 sys N` hands slot N to the host. The slot numbers mean
different things in the two runtimes that run IPOs:

| Runtime | Table | Slots | Seen in |
|---|---|---|---|
| INPA (v5.x IPOs) | INPA's own | 159, 0x00… | inpax `core/src/types/system-functions.ts` (`SystemFunctionMap`) |
| NCSEXPERT (v1.x CABI IPOs) | NCSEXPER CABI | 99, 0x00–0x62 | ncsx `inpax-cabi-provider/src/ncsexper-syscalls.ts` (`NCSEXPER_CABI_SLOTS`, from ncsserv.exe, checked 68/68 against bytecode) |

They share some functions (settimer, testtimer, exit, the conversions,
strcat/strlen/midstr, simnum/simdigital, apiJob/apiResult*), but under
different ids. The rest of the CABI table is CDH* (NCS coding: FSW/PSW,
CBD data, BinBuf, StrArray, errors) and has no INPA counterpart.

How the TS does it (verified by reading the code, 2026-11-28):
- inpax `interpreter.ts` `callSystemFunction`: host overrides
  (`VMConfig.systemFunctions`) first, then the interpreter's internal set
  (state machines, timers, conversions, …), then the dispatcher
  (UI/EDIABAS/PEM/DTM/SPS providers). Arguments are popped by the
  signature string, last parameter first; `out`/`inout` are refs written
  back after the call; `popFrame()` rebalances the stack afterwards.
- ncsx `apps/web/src/lib/cabi-syscall-overrides.ts` builds all 99 slots
  as overrides from the slot table: EDIABAS slots go to `CabiProvider`,
  utilities write sane out values, observability slots pop and no-op,
  ids above 0x62 throw.
- `CALLE` (0x0D) is the DLL import path (`runtime.nativeImports`), by name.

## C design

One table type, two tables, chosen per file:

```c
typedef struct ipx_vm ipx_vm_t;
typedef struct { uint8_t dir, type; } ipx_param_t;   /* IN/OUT/INOUT × value type */
typedef struct {                                      /* popped by the VM */
  ipx_value_t v;                                      /* IN, INOUT: the value */
  uint16_t ref;                                       /* OUT, INOUT: where to write */
} ipx_arg_t;
typedef int (*ipx_sys_fn)(ipx_vm_t *, ipx_arg_t *args, void *host);
typedef struct {
  const char *name;
  const ipx_param_t *params; uint8_t n_params; uint8_t variadic;
  ipx_sys_fn fn;                                      /* NULL: pop and no-op */
} ipx_sysfn_t;
typedef struct { const ipx_sysfn_t *slots; uint16_t n; } ipx_systable_t;

extern const ipx_systable_t ipx_sys_inpa, ipx_sys_cabi;
```

- The VM pops arguments by `params` (last first) into `args`, calls `fn`,
  writes `out` with `ipx_set_out(vm, ref, value)`, then drops the frame —
  the same order as the TS, so the stack stays balanced even for no-ops.
- Shared functions are one C function listed in both tables under their
  own ids (`sys_strcat` is INPA 0x?? and CABI 0x06).
- The table is picked by the host; the default follows the file:
  v1.x → CABI, v5.x → INPA.
- `fn` returns `IPX_OK`, `IPX_ERR` or `IPX_WAIT`. WAIT suspends the VM
  with the pc kept (input dialogs, message boxes, delays); the host's
  event loop resumes it. This replaces the TS's `async`. EDIABAS calls
  through edbxd block, so they don't need WAIT.
- Host side is a struct of callbacks (`ipx_host_t`: ui, ediabas, cabi,
  files, natives) so the VM stays free of OS-9; `platform/os9` fills it.
- `CALLE` looks the import name up in `host->natives`.

## What backs the CABI table

The 99 slots are thin; the work is `CabiProvider` (ncsx, 1.6k lines)
plus the `CdhContext` it reads — FA, ZCS/CVT, CBD data, which ncsx's
coder/cabd/daten packages build. Porting the table is small; running
NCS coding on the unit needs that NCS side ported too. First milestone:
the table with EDIABAS, string, timer, BinBuf and StrArray slots working,
the CDH data slots no-op, so CABI IPOs run their read paths.
