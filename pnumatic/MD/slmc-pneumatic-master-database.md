# SLMC 2450 mm Coating Line — Master Pneumatic System Database

* **Document Status:** Authoritative Consolidated Master Reference (`Rev 1.0 — Ready for GitHub md/`)
* **Project:** SLMC 2450 mm Coated Board Line (200–250 m/min)
* **Client / Site:** ICPS (Selloloz Pushesh Sepahan), Jey Industrial Zone, Isfahan, Iran — **Elevation 1,580 m** ($P_{\text{atm}} = 0.837\text{ bar(a)}$), summer peak **38–40 °C**, winter low **−5 to −8 °C**
* **OEMs:** SLMC (Shashi Light Industry Machinery Co., Ltd.) · Electrical Subcontractor: KTE (Shashi Kohte Electrical Complete Set of Equipment Co., Ltd.)
* **Consolidation Basis:** GitHub repo `omidanrahyabco/SLMC-Pneumatic-files` (`fb4542d`) + 13 converted AutoCAD DWGs (`SV22403-6Eng`, `Q01`–`Q07`, Colour Kitchen `KT Q01-+F1`, `DZ-*`, `D51-*`) + 7 physical plant-board photos + finalized header sizing (`DN80 / DN50 / DN40`).

---

## 1. Complete GitHub Repository Inventory (`omidanrahyabco/SLMC-Pneumatic-files`, commit `fb4542d`)

| Path in Repo | Type | Size | Pages / Lines | Summary |
| :--- | :---: | :---: | :---: | :--- |
| `README.md` | MD | 23 B | 1 line | Repo title header |
| `pnumatic/MD/pneumatic_of_slmc_coating_line.md` | MD | 30,208 B | 270 lines | Master box-to-device guide (`+F1–+F7`, `+M1–+M5`, `+DP2`, `+F-KT2–+F-KT4`), 69 cylinders, interlocks, site corrections |
| `pnumatic/SLMC Coating Line Pneumatic Routing & Control Box Guide.pdf` | PDF | 372,115 B | 4 pg | Formatted PDF version of routing & control box guide |
| `pnumatic/SLMC_Pneumatic_SLMC-PN-001_RevB_1405-09-24.pdf` | PDF | 69,272 B | 3 pg | Main line pneumatic schematic Rev B (15 Dec 2026): air supply, wet end, coating stations, dryer hoods, gloss calenders |
| `pnumatic/SLMC_Pneumatic_Kitchen_SLMC-PN-002_RevA_1405-09-25.pdf` | PDF | 65,829 B | 3 pg | Kitchen pneumatic schematic Rev A (16 Dec 2026): air supply & valve boxes `+F-KT2`, `+F-KT3`, `+F-KT4` |
| `pnumatic/SLMC/COA/F1..3-DP2-EL.pdf` | PDF | 205,076 B | 4 pg | Main line electrical schematics for `+F1..+F3` & `+DP2` |
| `pnumatic/SLMC/COA/F1..3-M1..4-DP2-PN.pdf` | PDF | 607,374 B | 7 pg | KTE pneumatic schematics matching uploaded `Q01`–`Q07` DWGs |
| `pnumatic/SLMC/COA/F4-F5-PN.pdf` | PDF | 220,795 B | 1 pg | Standalone felt tensioner pneumatic schematics (`+F4 → FU1`, `+F5 → FU3`) |
| `pnumatic/SLMC/COA/F6-F7-EL.pdf` | PDF | 111,212 B | 2 pg | Electrical schematics for `+F6` & `+F7` (from `+G07` S7-200 SMART) |
| `pnumatic/SLMC/COA/F6-F7-M5-PN.pdf` | PDF | 240,716 B | 3 pg | Pneumatic schematics for `+F6` (`FU2` + `CO2` hoods), `+F7` (`GC2`), `+M5` (`CO5`) |
| `pnumatic/SLMC/COA/M1-EL.pdf` | PDF | 71,189 B | 1 pg | Electrical schematic for `+M1` (`CO1` air knife) |
| `pnumatic/SLMC/COA/M2..4-EL.pdf` | PDF | 65,555 B | 1 pg | Electrical schematic for `+M2..+M4` (`CO2..CO4`) |
| `pnumatic/SLMC/COA/M5-EL.pdf` | PDF | 67,600 B | 1 pg | Electrical schematic for `+M5` (`CO5`) |
| `pnumatic/SLMC/KIT/F1-TL-EL.pdf` | PDF | 57,982 B | 1 pg | Kitchen `+F1-TL` electrical schematic / terminal ref |
| `pnumatic/SLMC/KIT/F1-TL-PN.pdf` | PDF | 76,477 B | 1 pg | Kitchen `+F1` pneumatic schematic (`KT Q01-+F1`) |
| `pnumatic/SLMC/KIT/F2-F3-F4-TL-EL.pdf` | PDF | 251,217 B | 5 pg | Kitchen `+F-KT2/3/4` electrical schematics (`KA36–KA79`) |
| `pnumatic/SLMC/KIT/F2-F3-F4-TL-PN.pdf` | PDF | 497,672 B | 4 pg | Kitchen `+F-KT2/3/4` pneumatic schematics (`OS1–OS24`) |

---

## 2. Finalized System Architecture, Header Sizing & Material Basis

### 2.1 Generation, Media Codes & Piping Class

* **Compressors:** 2× **37 kW** Y-Δ screw compressors (1 duty / 1 standby, interlocked), panel **`+AC`**, MDP breaker **`QF-AC`**. *(Note: steady demand of \~2.17 m³/min FAD fits a single 30 kW unit derated to \~3.9 m³/min @ 1,580 m / 40 °C; confirm SLMC's 6/10 m³/min claim before downsizing.)*
* **Treatment:** High-ambient aftercooler (**≥45 °C ambient / 1,580 m rated**), refrigerated air dryer, main air receiver.
* **Pressure Cascade:** Discharge **7.5–8.0 bar(g)** → Main Header **6.5–7.0 bar(g)** → QCS-HS **≥6.0 bar(g)** → Local FRLs step line/kitchen branches to **5.0 bar(g)**.
* **Media Codes:** `AOP` (operating compressed air), `AIN` (instrument air), `AEX` (exhaust air).
* **Piping Class:** **`16B10A`** (20# carbon steel / **ASTM A106 Gr. B Sch 40** seamless, or ASTM A53 Gr. B Sch 40); small-bore drops (`DN15–DN25`): Sch 40 CS or **AISI 304 SS Sch 40S**.
* **Design P/T:** **10 bar(g)** / **60 °C**; **Hydrostatic test: 15 bar(g) water** (never pneumatic-test at 11 bar g); **1% downward slope**, **top take-off 180° gooseneck branches**, auto condensate drains + manual blow-down valves at low points (Isfahan winter freeze protection).

### 2.2 Finalized Demand & Pipe Sizing Schedule (Isfahan 1,580 m, 40 °C, 5.0 bar(g))

| Section | Size | Design Peak Flow *(+15%)* | Velocity / Aged ΔP | Sch 40 Wall Check (ASME B31.3) | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Main Common Header** *(L_eq=148.5 m)* | **DN80 (3")** | **4.70–5.39 m³/min** *(steady: 2.17)* | 3.05–3.50 m/s · 0.015–0.019 bar | 5.49 mm vs 2.08 mm req. (**PASS 2.6×**) | 525 L internal vol. |
| **Coater Line Sub-Header** *(L_eq=50–80 m)* | **DN50 (2")** | **3.68–4.37 m³/min** *(incl. QCS)* | 5.26–6.24 m/s · 0.038–0.053 bar | 3.91 mm vs 1.96 mm req. (**PASS 2.0×**) | Matches SLMC 2" flange |
| **Kitchen Sub-Header** *(60 m, L_eq=81 m)* | **DN40 (1½")** | **1.02 m³/min** *(steady: 0.68)* | 2.41 m/s · 0.012 bar | 3.68 mm vs 1.91 mm req. (**PASS 1.9×**) | Add **`PSL-KT`** switch → Kitchen PLC |
| **Local Coater Air Receiver** | **300–500 L** | 66–86 L FAD burst | ≤0.2–0.3 bar sag | Rated ≥10 bar(g) | Near `CO1–CO5` |
| **Box Branches** *(all field boxes)* | **DN25 (1")** | Local station burst | Top take-off | Full-bore ball valve + local FRL | 180° gooseneck |
| **QCS-HS Scanner Drop** | **DN20–25 (¾"–1")** | **0.20 m³/min** *(>10 m³/h)* | **≥6.0 bar(g)** | Coalescing + carbon + dryer polish | Dedicated `AIN` line |
| **Silo Vibrator Drops (×6)** | **DN15 (½")** | **0.20–0.29 m³/min** ea. | Max 2 simultaneous | Adapt to G¼" port; local F+R+SV | GT-13 / GT-16 class |

---

## 3. Master Pneumatic Box Status & Cross-Reference Table (All Boxes)

| Box Tag | Physical Location *(Board Photos)* | Source DWG(s) / Repo PDFs | PLC / Relays / Control | Internal Valves & Outputs | Drawn? | Outputs Coded? |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **`+F1`** *(ML)* | Upper deck (`image_8e3386/42c5`), long line across hoods | `Q01-+F1.dwg` (`SV22227-6.2`) + `F1..3-M1..4-DP2-PN.pdf` | `+C00` S7-200 SMART (`Q9.6–Q17.7`), `KA21–KA30` | `YV1–YV5` (10 coils, Ø12) → **`CO1-HF1..3`** (`1#–3#`), **`CO3-HF1..2`** (`6#–7#`) — 10 cyls, **0 DI** | **Yes** | **Yes** |
| **`+F2`** *(ML)* | Near **`ZL4`** (`image_8e3386`) | `Q02-+F2.dwg` (`SV22227-6.3`) + `F1..3-M1..4-DP2-PN.pdf` | `+C00` (`Q20.0–Q20.7`), `KA31–KA38` | `YV1–YV4` (8 coils) → **`CO4-HF1..2`** (`10#–11#`), **`CO5-HF1..2`** (`8#–9#`) — 8 cyls + manual reg → **felt-guide corrector** (`COND`/`FU3`) | **Yes** | **Yes** |
| **`+F3`** *(ML)* | At **`GC1`** (`image_8e3386`) | `Q03-+F3.dwg` (`NS9915-7.1`; master says `S9045-7-1`) | `+C00`, `KA39–KA46` | `YV1–YV4` (3-pos, 8 coils) → **`GC1`** 4 nip air tyres (`1#, 2#` OS/DS) + manual → 4 duckbill nozzles | **Yes** | **Yes** |
| **`+F4`** *(ML)* | Near **`ZL3` / `FU1`** (`image_8e3386/42c5`) | `COA/F4-F5-PN.pdf` *(no standalone DWG uploaded)* | Standalone manual reg (outside PLC) | Single air unit → **`FU1`** felt tensioner cyl at `CY1` (≤3.5 kN/m) | **Yes (Repo PDF)** | **Yes** |
| **`+F5`** *(ML)* | At **`FU3` / `COND`** (`image_8e3386`) | `COA/F4-F5-PN.pdf` *(no standalone DWG uploaded)* | Standalone manual reg (outside PLC) | Single air unit → **`FU3`** felt tensioner cyl at `COND` (≤3.5 kN/m) | **Yes (Repo PDF)** | **Yes** |
| **`+F6`** *(ML)* | Near **`ZL1`** (`image_8e3386/42c5`) | `COA/F6-F7-M5-PN.pdf` + `F6-F7-EL.pdf` | `+G07` S7-200 SMART, `KA9–KA16` | `YV1` → **`FU2`** (`CY2`); `YV2` → **`CO2-HF1`** (`4#`); `YV3` → **`CO2-HF2`** (`5#`); `YV4` → **Spare** (8 coils) | **Yes (Repo PDF)** | **Yes** |
| **`+F7`** *(ML)* | At **`GC2`** (`image_8e3386`) | `COA/F6-F7-M5-PN.pdf` + `F6-F7-EL.pdf` | `+G07`, `KA17–KA24` | `YV1–YV4` (3-pos, 8 coils) → **`GC2`** 4 nip air tyres (`3#, 4#` OS/DS) + manual → 4 duckbill nozzles *(**WARN:** OS/DS order scrambled on KTE dwg!)* | **Yes (Repo PDF)** | **Yes** *(verify OS/DS)* |
| **`+M1`** *(ML)* | **`CO1` Air Knife** (`image_8e42c5`) | `Q04-+M1.dwg` + `Q05-+M1.dwg` (`SV22227-6.1`) + `M1-EL.pdf` | Local S7-200 SMART (`ST20+2×DT32`) | `YV1–YV7` (13 coils, `NO1–28`, Ø10) → 14 cyls (swing w/ 8 prox `CO1-PN-ZS1..8`, rotate, rod lift, baffle, push rod, press roll, hopper) | **Yes** | **Yes** |
| **`+M2`** *(ML)* | **`CO2`** (`+JXH1`, `image_8e3386/42c5`) | `Q06-+M2-4.dwg` (`WS3143—8.11`) + `M2..4-EL.pdf` | Local S7-200 SMART (`ST20+2×DT32`) | `YV1` **UNUSED** (2c), `YV2` clamp (2c), `YV3` beam (2c/4 prox), `YV4` app. roll (2c/4 prox), `YV5` pan (2c/4 prox), `YV6` 4 air sprays (1c) + manual blade air bag | **Yes** | **Yes** |
| **`+M3`** *(ML)* | **`CO3`** (`+JXH2`, **`ZL2`**, `image_8e42c5`) | `Q06-+M2-4.dwg` + `M2..4-EL.pdf` | Local S7-200 SMART | Same 18-port manifold, `YV1–YV6` (11 coils, 6 cyls, 12 prox, 4 sprays, manual air bag) | **Yes** | **Yes** |
| **`+M4`** *(ML)* | **`CO4`** (`+JXH`, near **`ZL4`**, `image_8e3386`) | `Q06-+M2-4.dwg` + `M2..4-EL.pdf` | Local S7-200 SMART | Same 18-port manifold, `YV1–YV6` (11 coils, 6 cyls, 12 prox, 4 sprays, manual air bag) | **Yes** | **Yes** |
| **`+M5`** *(ML)* | **`CO5`** (`+JXH3`, **`ZL5`**, `image_8e3386/42c5`) | `COA/F6-F7-M5-PN.pdf` + `M5-EL.pdf` | Local S7-200 SMART | Same 18-port manifold, `YV1–YV6` (11 coils, 6 cyls, 12 prox, 4 sprays, manual air bag) *(verify `QF10 X2:19-20`)* | **Yes (Repo PDF)** | **Yes** |
| **`+DP2`** *(ML)* | **`PO` Pope Reel** (`DP2 PN POP`, `image_8e3386`) | `Q07-+DP2.dwg` + `F1..3-DP2-EL.pdf` | **Hardwired 220 VAC** (NO PLC) | `YV1` (Ø16 primary fork arms ×2), `YV2` (Ø10 secondary arms ×2 — *check pneum vs hyd*), `YV3` (blow pipe); *2 cutter cyls un-drawn* | **Yes** | **Yes** *(cutter open)* |
| **Unwinder / Splicer** | Right end (`image_8e42c5`) | Placeholder in `SV22403-6Eng.dwg` | Standalone Delta DVP40ES2 / DL205 | Brake + 4"/6" core chucks (outside SLMC pneumatic box DWGs) | **Placeholder** | **Partial** |
| **`+F-KT1`** *(KT `+F1`)* | Colour Kitchen *(tag collision w/ ML `+F1`!)* | `KT Q01-+F1.dwg` (`2023-07-10`) + `KIT/F1-TL-PN.pdf` | Kitchen PLC / local | `SLT1`, `TYFB1`, `YV1–YV3` (`NO1–3`, Ø10) → **90# clay, 60# GCC, 90# GCC vibration ON/OFF** + 6 silo vibrator drops (`DN15`) | **Yes** | **Yes** |
| **`+F-KT2`** *(KT `+F2`)* | Colour Kitchen **Ground Floor** | `SLMC-PN-002` + `KIT/F2-F3-F4-TL-PN.pdf` + Board `8e0648/267f` | Kitchen PLC, `KA36–KA79` (14 relays) | `YV1–YV7` → **`OS3, OS4, OS5, OS9, OS10, OS17*, OS21`** *(**PHOTO NOTE:** `+F2-YV6` arrow is crossed out **`×`** & redirected to adjacent tank!)* | **Yes (Repo PDF)** | **Yes** *(verify YV6!)* |
| **`+F-KT3`** *(KT `+F3`)* | Colour Kitchen **Second Floor** | `SLMC-PN-002` + `KIT/F2-F3-F4-TL-PN.pdf` + Board `8e0648/267f` | Kitchen PLC, `KA36–KA79` (12 relays) | `YV1–YV6` → **`OS1, OS2, OS6, OS7, OS8, OS22`** (12 coils, limit switches `n#`) | **Yes (Repo PDF)** | **Yes** |
| **`+F-KT4`** *(KT `+F4`)* | Colour Kitchen **Front of Machine** | `SLMC-PN-002` + `KIT/F2-F3-F4-TL-PN.pdf` + Board `8e0648/267f` | Kitchen PLC, `KA36–KA79` (18 relays) + **4 `BACK2` relays** | `YV1–YV9` → **`OS11–16, OS18–20`** + **`+F4-YV10 → OS23` (`T70101` BACK2)** + **`+F4-YV11 → OS24` (`T70102` BACK2)** *(resolved by board photo `image_8e0648.jpg`!)* | **Yes (Repo PDF)** | **Yes** *(4 BACK2 relays TBD)* |
| **`+F1-TL`, `+M1-TL`, `+M2-TL`** | Colour Kitchen Electrical | `DZ-+F1/M1/M2-TL-01.dwg`, `D51-+M1-TL.dwg` | Electrical terminal tables & control schematic | **Electrical only** (not pneumatic): `QF1` Schneider C65N 10A/2P, `FU1` CHINT RT18/32 4A, `ABL2REM24045`, Siemens `OP1` `6AV6 643-0DD01-1AX1` | **Yes (Elec.)** | **Yes (Elec.)** |

---

## 4. Board Photo Equipment Codes Verified (`image_8dd86d`, `8de6c1`, `8df0ae`)

| Station | Hot-Air Dryer Hood Motors & Sensors | Exhaust Fan | Steam Valve / Temp |
| :--- | :--- | :--- | :--- |
| **`CO1`** | `CO1-HF1-M 37kW`, `CO1-HF2-M 37kW`, `CO1-HF3-M 37kW` (+ `CO1-RB-M 55kW`, `CO1-SF-M 11kW`) | `CO1-EF-M 4kW` | `CO1-HE1..3-SV`, `CO1-HF1..3-TT` |
| **`CO2`** | `CO2-HF1-M 45kW`, `CO2-HF2-M 45kW` | `CO2-EF-M 4kW` | `CO2-HE1..2-SV`, `CO2-HF1..2-TT` |
| **`CO3`** | `CO3-HF1-M 37kW`, `CO3-HF2-M 37kW` | `CO3-EF-M 4kW` | `CO3-HE1..2-SV`, `CO3-HF1..2-TT` |
| **`CO4`** | `CO4-HF1-M 45kW`, `CO4-HF2-M 45kW` | `CO4-EF-M 4kW` | `CO4-HE1..2-SV`, `CO4-HF1..2-TT` |
| **`CO5`** | `CO5-HF1-M 37kW`, `CO5-HF2-M 37kW` | `CO5-EF-M 4kW` | `CO5-HE1..2-SV`, `CO5-HF1..2-TT` |
| **Dryers / Calenders** | `FU1`, `FU2`, `COND+FU3`, `GC1`, `GC2`, `unwinder` | — | Chilled water (`آب چیلد`) on tank farm right wall |

---

## 5. Consolidated Discrepancies, Tag Collisions & Commissioning Checklist

* \[ \] **Reconcile `+F2-YV6` physical tank routing** — board photos `image_8e0648.jpg` & `image_8e267f.jpg` show a **crossed-out arrow (`×`)** on `+F2-YV6` redirected left to the adjacent tank (below `+F2-YV7`). Verify physical tubing & PLC tag before wet run.
* \[ \] **Number the 4 `BACK2` relays** driving `+F4-YV10` (`OS23` / `T70101`) & `+F4-YV11` (`OS24` / `T70102`), and confirm `1#–22#` limit-switch wiring in `+F-KT2..4`.
* \[ \] **Tag collision discipline:** Always prefix site labels `ML-` vs. `KT-` (both Main Line & Kitchen reuse `+F1`, `+F2`, `+F3`, `+F4`, and `+M1`).
* \[ \] **Verify `GC2` OS/DS hose order on `+F7`** (scrambled on KTE dwg; faceplate erroneously copied `"1#/2# gloss cylinder"` from `+F3`).
* \[ \] **Verify Pope Reel `YV2` secondary arms** (pneumatic on `+DP2` vs. hydraulic in 2022 proposal) and trace un-drawn **2-cylinder cutter beam** air supply.
* \[ \] **Confirm SLMC air demand basis** (6 vs. 10 m³/min vs. finalized 2.17 steady / 4.70–5.39 peak FAD), **CO1** edge sprays, **±50 mm felt guide** bleed, and exact **6 silo vibrator** L/min ratings.
* \[ \] **Keep `YV1` permanently de-energized** on `+M2–+M5` (metering-rod chamber unused; 8 coils total).
* \[ \] **Install safety permissives:** `PSL-KT` on Kitchen `DN40` header → Kitchen PLC; main air-header pressure switch on `DN50` line → coater PLC; stroke timers / fan-OFF interlocks on all 11 dryer hoods (**0 DI**).
* \[ \] **Legacy CAD typos (flagged verbatim):** `SV22403-6` BOM rows 23 (`Ø12`) & 24 (`Ø10`) both coded `APU10`; blank BOM row 12 (`APH10-04`); `300m` → `300 mm` in Remark 2; `SV22227-6.x` vs. `SV22403-6.x`; `WS3143—8.11` vs. `WS3143-8.1.1`; `NS9915-7.1` vs. `S9045-7-1`; `DXJ12/24/28` → `DXJL12/24/28`; `0P1` → `OP1`; `Airtac` (BOM) vs. `Festo` (Q-drawings) vs. `Airtec` (solenoids).
* \[ \] **Hydrostatic test** new carbon steel headers at **15 bar(g) with water**, drain & blow bone dry prior to connecting valves, nozzles, or QCS-HS.