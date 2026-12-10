# Port to HOI4 1.20.2.0

Port of CAPIE from HOI4 1.20.1.0 to 1.20.2.0 (CAPIE 1.7.3 → 1.7.4, branch `port-1.20.2`). Method and
tools as in [port-1.20.0.0.md](port-1.20.0.0.md) and `tools/port/README.md`; the old → new map by pin id
is `tools/port/map_1.20.2.0.json`.

- Old build: 1.20.1.0, `hoi4.exe` SHA-256 `B6EAC19F0EBF966A2BF2025C0FD1BAA187468E4078AD15BCFBB712A26F65E432`.
- New build: 1.20.2.0 (launcher "Operation Postern v1.20.2.0.25c1"), `hoi4.exe` SHA-256
  `7C0BE4EABF7DFF4B9F0196850587325668F383180AE27A6D50623CE307683ECF`, the file the Steam install held on
  10 December 2026. A private copy is kept for the next port.
- Addresses are RVAs from image base `0x140000000`.

## Result

Unlike 1.20.1.0 (a hotfix with identical code), 1.20.2.0 is a real rebuild: the file grew from 56,556,664
to 56,600,184 bytes and code and data moved. For CAPIE it still behaves like a move: every function that
CAPIE pins, hooks or calls has the same instructions as before (relocation fields aside), every pinned
instruction is the same instruction with the same structure offset, every vtable has the same slots, and
every token value is the same. All 231 byte pins, all 66 RIP/rel32 pins, 104 of 104 `rva::` constants and
the host and console constants moved. No layer is turned off; the port re-pins the build (hash, version,
accepted table, map) and the CAPIE release (1.7.4, build number 10704, no feature change).

## Method

1. `port.py locate --exe NEW`: all 136 anchors resolve, 0 problems.
2. `port.py triage`: the same picture as in 1.20.0.0 (72 moved, 154 moved (short), 1 bytes changed, 4 not
   found: the three `rebuild.case_*` jump-table entries and `host.get_session`, which no byte scan finds).
3. Function diff of both files (`tools/port/funcdiff.py`): 140,227 functions in the old and 140,317 in the
   new file, 133,696 (95.3 %) identical after masking RIP/rel32 fields. Every pin was moved by function
   and offset (`funcdiff.move`), every `rva::` constant by its anchor (`locate.json`), the host vtables by
   RTTI (`CGameApplication`, `CSession`, `CProxyServer`, `CNetworkServer`, `CDummyServer`, `CHuman`), the two
   session getters by vtable slot `0x88` (it holds `0x17FB30` and `0xB92190`), the console constants by the
   function diff and the RIP pins that reference them. The map was built by a scratch script that combines
   these results; `map_1.20.2.0.json` is its output after the manual items below.
4. Every pin (231 byte pins) was compared old against new instruction by instruction (mnemonic and operands,
   RIP/rel32 targets masked): they are equal, except the two stack displacements below and the three jump
   table entries (data, not instructions). Every RIP pin's new displacement was read at the moved
   instruction and its target computed from the new bytes.
5. `port.py --map map_1.20.2.0.json generate` (all signatures unique in `.text`, no DIR64 relocation in any
   pin), `apply`, then the hand work below, then `plugin/capie/build.ps1`.

### Items placed by meaning, not by alignment

- `caption.F8915` and `caption.F7B47` (the token registrations in the 2,299-block function): the function
  diff again placed them one block off (`diplomacy_tab`). They were re-found by the string literals:
  `politics_tab` (block `F8AF3`, token DWORD `29D7680`) and `parent_window_token` (block `F7D25`, token DWORD
  `2B3F05C`). In both, `mov rcx,[rsp+1AF58]` is now `[rsp+1AF50]` and `[rsp+1AD68]` is now `[rsp+1AD60]`
  (the compiler's frame of the huge function shrank by 8); the pins identify the registration of the
  token literal, so nothing else changes.
- `rebuild.mode_bound` (`FBD2C9`) and the three `rebuild.case_*` entries: the switch moved by `+0x1D50`; the
  table is now at `FBD51C` and its entries (`FBD2E7`, `FBD421`, `FBD445`) are the old case addresses plus
  `0x1D50`. The generator disassembled the table as code, so the three patterns were set by hand
  (`e7d2fb00`, `21d4fb00`, `45d4fb00`), as was `rebuild_mode_table`.
- `host.get_machine_id` (`149633F`): the pin starts with the `int3` padding byte before the function, which
  lies outside any indexed function; the function moved to `1496340` (exact).
- `colour.map_colors`, `colour.refresh` and `sprite.release_nolock`: their patterns end in a partial
  instruction on purpose; the generator cuts at the last whole instruction, so the old byte count was
  restored (the new bytes equal the old pattern).
- The idler's session getter (`idler_get_session`, `B92190`) is set by hand: `apply` skips it.

## What changed in the sources

- Pin tables, `game_layout.hpp`, `host_probe.hpp`, `console_layout.hpp` and 227 test literals by `apply`.
  Test fixtures that encode addresses were fixed by hand: the two `flip` addresses of `variable_find` and
  `variable_get` (`name_layer_pins_exe_test`), the table address in `colour_layer_pins_exe_test`, the page
  bases of `colour_layer_test` (`33EE000` for the game state, idler and define globals, `33F8000` for the map
  global), the fake image size of five editor tests (`3518000`: the focus manager global is at `3511980`),
  the null edit box vtable of `public_editor_test` (`2BD6F20`) and the `0x238431A` of `focus_release_test`
  (written with an `ll` suffix, which `retest` does not rewrite).
- `accepted-1.20.2.0.json` (47 signatures from the generated tables, 39 constants from `locate.json`),
  pinned in `check_signature_table.py` by SHA-256 (`2E95C8D5…`).
- `game_build.hpp`: hash, `game_version` 1.20.2.0, `capie_release` 1.7.4, `capie_build_number` 10704; the
  launcher's `GameSha256`; the pinned-build strings of `capie_core` and the injector; the tests'
  `CAPIE_BUILD` and `capie_ver`; the changelog and the supported-build lines of the README, the site, the
  diagrams and the Workshop texts.

## In-game test

On 1.20.2.0 (main menu "Operation Postern v1.20.2.0.25c1"), single player, German Reich 1936, the "CAPIE"
switch mod and the Rename Anything dev mod, `capie_core.dll` and `capie_editor.dll` (debug) injected by
`capie_injector.exe`:

- the injector accepted the executable and both DLLs initialised;
- the Politics panel shows the editor pencils and the editor opened (Name, Flag, Colour tabs);
- a new country name appeared in the panel title and on the map label;
- a colour picked in the Colour tab changed the country's colour on the map.

Not tested in this run: the flag and portrait layers, total conversions on 1.20.2.0, multiplayer.
