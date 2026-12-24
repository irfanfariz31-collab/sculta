---
name: bina-part
description: Build a 3D part with Sculta, verify it is watertight, render a preview and deliver STL. Use when the user asks to make a 3D part, bracket, plate or enclosure, e.g. "buat bracket L 40x30x5 mm dengan 2 lubang 4 mm".
---

# Bina part 3D

Reply in the user's language.

1. Binary is `target/release/sculta` in the repo root. If missing, run `cargo build --release`.
2. Run `target/release/sculta spec` if you need syntax beyond the example below.
3. Choose sensible values for missing dimensions and list every assumption in the reply. A hole size such as "4 mm" means diameter, so `cyl` takes radius 2.
4. Write outputs outside the repo (scratchpad). Start the script with `units("mm")`.

```sh
target/release/sculta eval --strict --out "$OUT/part.stl" --render "$OUT/part.png" <<'SCULTA'
units("mm")
bracket = box(40, 20, 5, at=(20,0,2.5))
  | add(box(5, 20, 30, at=(2.5,0,15)))
  | cut(cyl(2, 12, at=(28,0,2.5)))
  | cut(cyl(2, 12, at=(2.5,0,20), rot=(0,90,0)))
features(bracket)
SCULTA
```

5. Check `WT=ok NM=0 B=0`, `size=`, and that `features` lists the expected bores. Never drop `--strict`.
6. Look at the PNG before sending. Send the STL and PNG to the user.

STL has no unit field: tell the user the numbers are millimetres.
