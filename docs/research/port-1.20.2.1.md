# Port to HOI4 1.20.2.1

Port of CAPIE from HOI4 1.20.2.0 to 1.20.2.1 (CAPIE 1.7.4 → 1.7.5, branch `port-1.20.2.1`). Method and
tools as in [port-1.20.2.0.md](port-1.20.2.0.md) and `tools/port/README.md`; the old → new map by pin id
is `tools/port/map_1.20.2.1.json`.

- Old build: 1.20.2.0, `hoi4.exe` SHA-256 `7C0BE4EABF7DFF4B9F0196850587325668F383180AE27A6D50623CE307683ECF`.
- New build: 1.20.2.1 (launcher "Operation Postern v1.20.2.1.0f3f"), `hoi4.exe` SHA-256
  `D4584FDAF6593CA08696715C8FB773A87BDE28727C92B6B7F796C9B01AAB16FE`, the file the Steam install held on
  16 December 2026. A private copy is kept for the next port.
- Addresses are RVAs from image base `0x140000000`.

## Result

The file has the same size as 1.20.2.0 (56,600,184 bytes) and the same section layout. `.text` grew by
`0x100` bytes; `.rdata`, `.data` and `.rsrc` keep their size, and every vtable, global and token that CAPIE
uses is at the same address (vtables checked by their RTTI class name, globals by the RIP targets read from
the new code). For CAPIE it is a move: every function that CAPIE pins, hooks or calls has the same
instructions as before (relocation fields aside), and every pinned instruction has the same structure
offset. No layer is turned off; the port re-pins the build (hash, version, accepted table, map) and the
CAPIE release (1.7.5, build number 10705, no feature change).

## Method

1. `port.py locate --exe NEW`: all 136 anchors resolve, 0 problems.
2. `port.py triage`: 30 unchanged, 42 moved, 154 moved (short), 1 bytes changed, 4 not found (the three
   `rebuild.case_*` jump-table entries and `host.get_session`, as in every port).
3. Function diff (`tools/port/funcdiff.py`): 140,317 functions in the old and 140,277 in the new file,
   138,847 (98.9 %) identical after masking RIP/rel32 fields. A scratch script moved every value of
   `map_1.20.2.0.json` by function and offset: 353 exact, 18 inside a changed function (placed by
   instruction alignment and then checked by disassembly), 14 outside any function (data, see above).
   RIP targets were read from the new bytes and compared with the constants.
4. `port.py --map map_1.20.2.1.json generate` (all 83 signatures unique in `.text`, no DIR64 relocation),
   `apply` (99 test literals), then the hand work below.

### Items checked or placed by hand

- `focus.2379F30` (triage: "bytes changed"): the triage's candidate was a wrong global hit. The function
  diff places it exactly at `23843F0`; the instructions are the same, only the RIP field and the jump
  target differ.
- `caption.F8915` and `caption.F7B47` stay at `F8AF3` and `F7D25` with the same token loads and the same
  stack displacements (`[rsp+1AF50]`, `[rsp+1AD60]`).
- The map-mode switch moved by `+0x20`: table `FBD53C` (`rebuild_mode_table`), entries `07d3fb00`, `41d4fb00`
  and `65d4fb00` (cases `FBD307`, `FBD441`, `FBD465`), builders `FBD5A0`,
  `FC01D0`, `FBF300`.
- `host.get_machine_id` is the padding byte before the moved function (`14963BF`).
- `colour.map_colors`, `colour.refresh` and `sprite.release_nolock` keep their partial last instruction
  (restored after `generate`; the new bytes equal the old pattern).
- The idler's session getter is unchanged (`B92190`, slot `0x88` of the in-game idler's vtable).
- Test literals `apply` does not rewrite: the table address in `colour_layer_pins_exe_test` and the
  `ll`-suffixed address in `focus_release_test`.

## What changed in the sources

- Pin tables, `game_layout.hpp`, `console_layout.hpp` and 99 test literals by `apply`, plus the hand items
  above.
- `accepted-1.20.2.1.json` (47 signatures from the generated tables, the `rva::` constants from
  `locate.json`, the other constants unchanged), pinned in `check_signature_table.py` by SHA-256.
- `game_build.hpp`: hash, `game_version` 1.20.2.1, `capie_release` 1.7.5, `capie_build_number` 10705; the
  launcher's `GameSha256`; the pinned-build strings of `capie_core` and the injector; the tests'
  `CAPIE_BUILD` and `capie_ver`; the changelog and the supported-build lines of the README, the site, the
  diagrams and the Workshop texts.

## Offline result

`plugin/capie/build.ps1`: every offline test and every `*_exe_test` against the 1.20.2.1 executable
passes; the console developer build and its tests pass; `check_signature_table.py` 91 checks, 0 failures.

## In-game check

On 1.20.2.1 (Steam), the "CAPIE" switch mod and the Rename Anything dev mod, `capie_core.dll` and
`capie_editor.dll` (debug) injected by `capie_injector.exe` into the running game:

- the injector accepted the executable and both DLLs initialised;
- `capie_core.log`: 12 hooks, name, flag, portrait (paths on) and colour layers on; the first
  UpdateNames and `set_variable` calls passed through the hooks;
- `capie_editor.log`: fault latch shared, catalogs on (VP view, flag and portrait), host probe on,
  every editor, caption and focus fingerprint unique, caption refresh armed.

Not done in this run: renaming through the editor in a campaign (no screen control in this session).
The code CAPIE uses is the same as in 1.20.2.0, where that was tested.
