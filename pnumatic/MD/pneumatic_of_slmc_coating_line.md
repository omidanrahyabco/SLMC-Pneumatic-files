# SLMC 2450 mm Board Coating Line — Pneumatic System Master Documentation

* **Project:** SLMC 2450 mm Paperboard Coating Line (200–250 m/min)
* **Client:** ICPS (Selloloz Pushesh Sepahan), Jey Industrial Zone, Isfahan, Iran
* **Process & Machinery Supplier:** SLMC (Shashi Light Industrial Machinery Co., Ltd., Jingzhou, Hubei, China)
* **Electrical Subcontractor (SLMC):** KTE (Shashi Kohte Electrical Complete Set of Equipment Co., Ltd.)
* **Installation, PLC, Pneumatic & Utility Engineering:** Omidan Rahyab Zagros — PLC and Control Team (Prepared by Eng. A. Bayati, Approved by Eng. M. Shahidi)
* **Reference Pneumatic Drawings & Site Corrections Incorporated:**
  * `SLMC-PN-001` (Sheet 2 of 3, Rev B, Date: 15 Dec 2026 / 1405-09-24): *Dryer hoods, felt tensioners, gloss calenders — valve boxes +F1, +F2, +F3, +F4, +F5, +F6, +F7*
  * `SLMC-PN-002` (Sheet 1 of 3, Rev A, Date: 16 Dec 2026 / 1405-09-25): *Air supply and valve boxes +F-KT2, +F-KT3, +F-KT4 (Kitchen valves)*
  * KTE Electrical Line Set (2023-06-20) & Expansion Set `"newCoater"` (2024-05-28)
  * **Site As-Built Verification Corrections (Applied):**
    * **`+F1`** controls **`CO1`** dryer hoods (`1#–3#`) and **`CO3`** dryer hoods (`6#–7#`).
    * **`+F6`** controls **`CO2`** dryer hoods (`4#–5#`, plus 1 spare) AND **`FU2`** (second felt tensioner).
    * **`+F2`** controls **`CO4`** dryer hoods (`10#–11#`) and **`CO5`** dryer hoods (`8#–9#`), plus the felt-guide corrector.
    * **`+F4`** and **`+F5`** are standalone main-line pneumatic boxes, each housing a single felt tensioner air unit: **`+F4` $\rightarrow$ `FU1`** and **`+F5` $\rightarrow$ `FU3`**.
    * **`+M4` $\rightarrow$ `CO4`** and **`+M5` $\rightarrow$ `CO5`** (direct sequential mapping `M1..M5 = CO1..CO5`).
    * Colour Kitchen pneumatic boxes are designated **`+F-KT2`**, **`+F-KT3`**, and **`+F-KT4`** to eliminate any tag collision with main-line `+F` boxes.

---

## 1. System Architecture, Compressed-Air Supply & Hardware Basis

### 1.1 Scope of Supply Split
* **SLMC Scope:** All pneumatic cylinders (including dryer-hood lift cylinders), pneumatic valves/elements, FRL units ("gas source dyad"), cylinder hoses, quick-release couplings, on-frame tubing, and connection fittings up to the field pneumatic control boxes (`+F1`–`+F7`, `+M1`–`+M5`, `+DP2`, `+F-KT2`–`+F-KT4`).
* **ICPS / Contractor Scope:** Compressed-air generation (compressors, dryers, receivers), main plant compressed-air header (preliminary **DN100**, ring main recommended, piping class **16B10A** — 20# carbon steel), branch piping to field pneumatic boxes and standalone pneumatic consumers, and instrument-air supply to the QCS scanner.

### 1.2 Compressed-Air Generation, Media Codes & Demand Status
* **Compressors:** Two **37 kW** compressors with **star-delta (`Y-Δ`)** starters (1 duty / 1 standby, interlocked), fed from MDP breaker `QF-AC` via compressor panel `+AC` *(reversing an earlier VFD note)*.
* **Media Codes (P&ID):**
  * `AOP` — Operating compressed air
  * `AIN` — Instrument air
  * `AEX` — Exhaust air
* **Piping Class:** `16B10A` (20# carbon steel) for compressed air (`AOP` / `AIN`).
* **Unreconciled Air Demand (Open Discrepancy):**
  * SLMC's later consumption list states **6 m³/min at 0.4–0.6 MPa** (*"for process reference only"*).
  * SLMC's May 2022 technical proposal utility sheet states **10 m³/min at 5.0 kg/cm²(g)** (plus instrument air at **4.0–4.5 kg/cm²(g)**) and **0.5 MPa** in basic data.
  * *Engineering Rule:* Do not finalize compressor frame upgrades against either figure until SLMC confirms the basis (normal vs. peak vs. free air delivery).
* **MianYang TOC QCS-HS Scanner Air Requirement:** Requires **>10 m³/h** of clean, dry instrument air at **6 bar** for sensor head air-wipe and cooling.

### 1.3 OEM Pneumatic Component Brands & Solenoid Totals
* **Air Cylinders (including dryer-hood cylinders):** Airtac / Zaoqing
* **Pneumatic Elements, FRLs & Fittings:** Airtac
* **Electromagnetic (Solenoid) Valves:** Airtec
* **Solenoid Voltage & Coil Count:** All solenoid valves operate at **220 VAC**, switched via 24 VDC PLC interposing relays:
  * **99 PLC-driven solenoid coils** on the main line (including **8 unused coils** for metering-rod pressure chambers `YV1` on `CO2–CO5`)
  * **6 hardwired manual pushbutton coils** on `+DP2` (Pope Reel)
  * **48 PLC-driven solenoid coils** in the Colour Kitchen (24 valves × 2 coils work/reset across `+F-KT2`, `+F-KT3`, `+F-KT4`)

---

## 2. Exact Pneumatic Control Box to Device Mapping

### 2.1 Main Line Pneumatic Control Boxes (`+F1`–`+F7`, `+M1`–`+M5`, `+DP2`)

#### Box `+F1` (Main Line — Dryer Hoods of `CO1` and `CO3`)
* **Drawing Reference:** `SLMC-PN-001` Sheet 2/3 (with handwritten annotation `CO1–CO3`)
* **Upstream PLC & Relays:** `+C00` S7-200 SMART (`PLC9–13`) via interposing relays **`KA21–KA30`**
* **Valve Configuration:** 5 double-coil 220 VAC solenoid valves (`YV1–YV5`, **10 coils total**) supplying **10 double-acting lift cylinders** (`×10`, 2 cylinders per hood, operator side, one-side hinge).
* **Exact Connections:**
  * **`YV1`** (`+C00` `Q9.6` / `Q9.7`, relays `KA21/KA22`) $\rightarrow$ **Dryer Hood `1#`** (`CO1-HF1`, **2 lift cylinders**) — *Station: **`CO1`***
  * **`YV2`** (`+C00` `Q17.0` / `Q17.1`, relays `KA23/KA24`) $\rightarrow$ **Dryer Hood `2#`** (`CO1-HF2`, **2 lift cylinders**) — *Station: **`CO1`***
  * **`YV3`** (`+C00` `Q17.2` / `Q17.3`, relays `KA25/KA26`) $\rightarrow$ **Dryer Hood `3#`** (`CO1-HF3`, **2 lift cylinders**) — *Station: **`CO1`***
  * **`YV4`** (`+C00` `Q17.4` / `Q17.5`, relays `KA27/KA28`) $\rightarrow$ **Dryer Hood `6#`** (`CO3-HF1`, **2 lift cylinders**) — *Station: **`CO3`***
  * **`YV5`** (`+C00` `Q17.6` / `Q17.7`, relays `KA29/KA30`) $\rightarrow$ **Dryer Hood `7#`** (`CO3-HF2`, **2 lift cylinders**) — *Station: **`CO3`***

#### Box `+F2` (Main Line — Dryer Hoods of `CO4` and `CO5` & Felt-Guide Corrector)
* **Drawing Reference:** `SLMC-PN-001` Sheet 2/3 (with handwritten annotation `CO4–CO5`)
* **Upstream PLC & Relays:** `+C00` S7-200 SMART via interposing relays **`KA31–KA38`** (plus unswitched compressed-air branch)
* **Valve Configuration:** 4 double-coil 220 VAC solenoid valves (`YV1–YV4`, **8 coils total**) supplying **8 double-acting lift cylinders** (`×8`, 2 cylinders per hood) + 1 manual pressure regulator.
* **Exact Connections:**
  * **`YV1`** (`+C00` `Q20.0` / `Q20.1`, relays `KA31/KA32`) $\rightarrow$ **Dryer Hood `10#`** (`CO4-HF1`, **2 lift cylinders**) — *Station: **`CO4`***
  * **`YV2`** (`+C00` `Q20.2` / `Q20.3`, relays `KA33/KA34`) $\rightarrow$ **Dryer Hood `11#`** (`CO4-HF2`, **2 lift cylinders**) — *Station: **`CO4`***
  * **`YV3`** (`+C00` `Q20.4` / `Q20.5`, relays `KA35/KA36`) $\rightarrow$ **Dryer Hood `8#`** (`CO5-HF1`, **2 lift cylinders**) — *Station: **`CO5`***
  * **`YV4`** (`+C00` `Q20.6` / `Q20.7`, relays `KA37/KA38`) $\rightarrow$ **Dryer Hood `9#`** (`CO5-HF2`, **2 lift cylinders**) — *Station: **`CO5`***
  * **Manual Regulator Branch (No Solenoid):** $\rightarrow$ **Felt-Guide Air-Bag Corrector** (`COND` / `FU3`, ±50 mm auto-guide pneumatic corrector).

#### Box `+F3` (Main Line — Gloss Calender `GC1` Nip Air Tyres & Duckbill Nozzles)
* **Drawing Reference:** `SLMC-PN-001` Sheet 2/3
* **Upstream PLC & Relays:** `+C00` S7-200 SMART via interposing relays **`KA39–KA46`** + local pushbuttons/lamps wired to `+C00`
* **Valve Configuration:** 4 three-position double-coil 220 VAC solenoid valves (`YV1–YV4`, **8 coils total**) + manual hand valves.
* **Exact Connections:**
  * **`YV1–YV4` (3-position valves):** $\rightarrow$ **`GC1` Nip Air Tyres (`×4`)** — Nips `1#` & `2#`, Operator Side (`OS`) & Drive Side (`DS`) *(called "lifting arms" / 加压气胎; working nip load 60–80 kN/m, design max 120 kN/m)*.
  * **Manual Hand Valves (No Solenoid):** $\rightarrow$ **`GC1` Duckbill Nozzles (`×4`)** — 2 nozzles on each side of each press/soft roll (`GC1-SR1`, `GC1-SR2`) for rubber-surface cooling air.

#### Box `+F4` (Main Line — Felt Tensioner `FU1` Air Unit)
* **Drawing Reference:** `SLMC-PN-001` Sheet 2/3 (handwritten margin note `(F4, F5)` confirming dedicated main-line boxes)
* **Control Mode:** Standalone pneumatic regulator / air unit (outside PLC; no solenoid valve).
* **Exact Connections:**
  * **Single Felt Tensioner Air Unit:** $\rightarrow$ **`FU1` Felt Compensation / Tensioner Cylinder (`×1`)** at single drying cylinder **`CY1`** (maintains dynamic felt tension below the **3.5 kN/m** dry-wire limit).

#### Box `+F5` (Main Line — Felt Tensioner `FU3` Air Unit)
* **Drawing Reference:** `SLMC-PN-001` Sheet 2/3 (handwritten margin note `(F4, F5)` confirming dedicated main-line boxes)
* **Control Mode:** Standalone pneumatic regulator / air unit (outside PLC; no solenoid valve).
* **Exact Connections:**
  * **Single Felt Tensioner Air Unit:** $\rightarrow$ **`FU3` Felt Compensation / Tensioner Cylinder (`×1`)** at the 4-cylinder conditioning stack **`COND`** (maintains dynamic felt tension below the **3.5 kN/m** dry-wire limit).

#### Box `+F6` (Main Line — Second Felt Tensioner `FU2` & Dryer Hoods of `CO2`)
* **Drawing Reference:** `SLMC-PN-001` Sheet 2/3 (with handwritten annotation `CO2` and checkmark on `FU2`)
* **Upstream PLC & Relays:** `+G07` S7-200 SMART (`ST20 + DT32 + DT08`) via interposing relays **`KA9–KA16`**
* **Valve Configuration:** 4 double-coil 220 VAC solenoid valves (`YV1–YV4`, **8 coils total**) supplying 1 felt-tensioner cylinder (`×1`) and 4 hood lift cylinders (`×4`, plus 1 spare valve).
* **Exact Connections:**
  * **`YV1`** (`+G07` relays `KA9/KA10`) $\rightarrow$ **`FU2` Second Felt Tensioner / Compensation Cylinder (`×1`)** at single drying cylinder **`CY2`** (travel limits `ZS1`/`ZS2` are wired directly into motor starter coils, not PLC inputs).
  * **`YV2`** (`+G07` `Q8.5` / `Q8.6`, relays `KA11/KA12`) $\rightarrow$ **Dryer Hood `4#`** (`CO2-HF1`, **2 lift cylinders**) — *Station: **`CO2`***
  * **`YV3`** (`+G07` `Q8.7` / `Q9.0`, relays `KA13/KA14`) $\rightarrow$ **Dryer Hood `5#`** (`CO2-HF2`, **2 lift cylinders**) — *Station: **`CO2`***
  * **`YV4`** (`+G07` `Q9.1` / `Q9.2`, relays `KA15/KA16`) $\rightarrow$ **Spare Hood Valve (Unassigned)** (1 valve / 2 coils; assumed spare based on `F6` 3# drying-box terminal allocation).

#### Box `+F7` (Main Line — Gloss Calender `GC2` Nip Air Tyres & Duckbill Nozzles)
* **Drawing Reference:** `SLMC-PN-001` Sheet 2/3
* **Upstream PLC & Relays:** `+G07` S7-200 SMART via interposing relays **`KA17–KA24`** + local pushbuttons/lamps wired to `+G07` *(Note: Faceplate labels on `F7` erroneously say `"1#/2# gloss cylinder"` copied from `F3`; physically they control `GC2` Nips `3#` and `4#`.)*
* **Valve Configuration:** 4 three-position double-coil 220 VAC solenoid valves (`YV1–YV4`, **8 coils total**) + manual hand valves.
* **Exact Connections:**
  * **`YV1–YV4` (3-position valves):** $\rightarrow$ **`GC2` Nip Air Tyres (`×4`)** — Nips `3#` & `4#`, Operator Side (`OS`) & Drive Side (`DS`) *(Note: Valve-to-side order is scrambled on the KTE schematic; verify OS/DS mapping during commissioning).*
  * **Manual Hand Valves (No Solenoid):** $\rightarrow$ **`GC2` Duckbill Nozzles (`×4`)** — 2 nozzles on each side of each press/soft roll (`GC2-SR1`, `GC2-SR2`) for rubber-surface cooling air.

#### Box `+M1` (Air Knife Station `CO1` — Local Control & Pneumatic Box)
* **Power & PLC:** Fed from `+G00` (16 A feeder); houses its own local **Siemens S7-200 SMART** (`CPU ST20 + 2 × EM DT32` = `44 DI / 40 DO`).
* **Valve Configuration:** **7** PLC-driven 220 VAC valves (`YV1–YV7`, **13 coils total**) supplying **14 double-acting pneumatic cylinders (`7 × 2`)**.
* **Exact Connections:**
  * **`YV1`** (2 coils, 3-position valve) $\rightarrow$ **Air Knife Swing Cylinders (`×2`)** — Equipped with **8 inductive proximity switches** (`CO1-PN-ZS1` through `CO1-PN-ZS8`) for position feedback.
  * **`YV2`** (1 coil) $\rightarrow$ **Air Knife Rotate Cylinders (`×2`)** — No limit switches.
  * **`YV3`** (2 coils) $\rightarrow$ **Metering-Rod Lift Cylinders (`×2`)** — Pushes metering rod clear of the sheet during web threading.
  * **`YV4`** (2 coils) $\rightarrow$ **Baffle Plate (`挡料板`) Cylinders (`×2`)** — Splash/coating baffle positioning (reconciled Vol. 16/18 count from 12 to 14 cylinders).
  * **`YV5`** (2 coils) $\rightarrow$ **Bypass Rod / "Push Rod" (`推杆`) Cylinders (`×2`)** — Web bypass positioning during threading/wash.
  * **`YV6`** (2 coils) $\rightarrow$ **Small Press Rolls Lift Cylinders (`×2`)** — Lifts/engages the two Ø190 chrome-plated press rolls mounted on a common support.
  * **`YV7`** (2 coils) $\rightarrow$ **Colour Hopper / Chute (`料槽`) Lift Cylinders (`×2`)** — Raises/lowers the `CO1` coating pan. *(Note: The `CO1` Ø310 rubber-covered applicator roll is fixed — no pneumatic cylinder.)*

#### Boxes `+M2`, `+M3`, `+M4`, `+M5` (Blade Coaters `CO2`, `CO3`, `CO4`, `CO5`)
* **Station-to-Box Assignment (Sequential `M2..M5 = CO2..CO5`):**
  * **`+M2`** $\rightarrow$ **Coater `CO2`** (Back Coat 1 / Starch Sizing; junction box `+JXH1`)
  * **`+M3`** $\rightarrow$ **Coater `CO3`** (Mid Coat, Top; junction box `+JXH2`)
  * **`+M4`** $\rightarrow$ **Coater `CO4`** (Back Coat 2; junction box `+JXH`)
  * **`+M5`** $\rightarrow$ **Coater `CO5`** (Top Coat; junction box `+JXH3`)
  *(Note: On KTE's legacy electrical drawings, `"3# coated"` was `CO5` and `"4# coated"` was `CO4` because `CO4` was added in the expansion set; physically and functionally `+M4` supplies `CO4` and `+M5` supplies `CO5`.)*
* **Power & PLC:** Each box is fed from `+G00` (16 A feeders; verify `+M5` landing on `QF10 X2:19-20`) and houses its own local **Siemens S7-200 SMART** (`CPU ST20 + 2 × EM DT32` = `44 DI / 40 DO`).
* **Valve & Manifold Configuration per Box:** Each coater has an **18-port pneumatic/water manifold plate** (split Operator Side `Op.` / Drive Side `Dr.`), **6 PLC-driven 220 VAC solenoid valves (`YV1–YV6`, 11 coils per station = 44 coils total)**, **6 double-acting cylinders (`3 × 2`)**, **12 inductive proximity switches** wired via `+JXH#`, and **1 manual pressure regulator**.
* **Exact Connections per Blade Coater (`CO2`, `CO3`, `CO4`, `CO5`):**
  * **`YV1`** (2 coils) $\rightarrow$ **Metering-Rod Pressurized Gas Chamber (`"Rod press"` port)** — **UNUSED (8 coils across 4 coaters)**. Mechanically present on the common manifold, but metering-rod hardware was never supplied; leave PLC outputs de-energized.
  * **`YV2`** (2 coils) $\rightarrow$ **Blade-Holder Clamp / Release (`"Blade clamp"` & `"Blade tripping"` ports)** — Clamps and releases the blade in its holder. **No position switches and no separate hardwired emergency trip valve** (the manifold's `"Blade tripping"` port is simply the release side of `YV2`).
  * **`YV3`** (2 coils) $\rightarrow$ **Blade Beam Up / Down Cylinders (`×2`, OS & DS)** — Independent OS/DS ports on manifold; **4 inductive proximity end-switches** (OS up/down, DS up/down via `+JXH#`). *(Note: Blade beam angle is driven by a 0.75 kW VFD motor `CO#-BB`, not pneumatics.)*
  * **`YV4`** (2 coils) $\rightarrow$ **Applicator ("Feed") Roll Up / Down Cylinders (`×2`, OS & DS)** — Independent OS/DS ports on manifold; **4 inductive proximity end-switches** (OS up/down, DS up/down via `+JXH#`).
  * **`YV5`** (2 coils) $\rightarrow$ **Colour Hopper / Pan (`料槽`) Up / Down Cylinders (`×2`, OS & DS)** — Raises/lowers coating pan with station; **4 inductive proximity end-switches** (OS up/down, DS up/down via `+JXH#`).
  * **`YV6`** (1 coil) $\rightarrow$ **Coater Cleaning / Wash Air Sprays (`×4 nozzles/coater`)** — Supplies 2 feed-roll air-spray nozzles + 2 back-roll air-spray nozzles per coater (paired with unswitched `"Spray water"` and `"Rod lubrication water"` manifold ports).
  * **Manual Pressure Regulator (Outside PLC):** $\rightarrow$ **Blade-Loading Air Bag (`1 per coater`)** — Presses the blade holder against 6 mechanical stop blocks per station.

#### Box `+DP2` (Pope Reel `PO` Operator Console & Hardwired Pneumatic Box)
* **Power & Control Mode:** Fed from `+G00` (16 A feeder); **100% hardwired 220 VAC pushbuttons — NO PLC control**.
* **Valve Configuration:** **3 double-coil 220 VAC solenoid valves (`YV1–YV3`, 6 coils total)** supplying **4 drawn cylinders + 1 blow pipe** (plus 2 un-drawn cutter cylinders on site).
* **Exact Connections:**
  * **`YV1`** (2 coils, with own pressure regulators) $\rightarrow$ **Primary Winding Fork Arms Cylinders (`×2`, OS & DS, Ø16)** — Spool nip pressure and push-roll actuation.
  * **`YV2`** (2 coils) $\rightarrow$ **Secondary Loading Arms Cylinders (`×2`, OS & DS, Ø10)** — Pressurize / disengage secondary arms *(mistranslated as `"pay arm"` on KTE drawing; drawn pneumatic on `+DP2` vs. hydraulic in 2022 proposal — site verification item)*.
  * **`YV3`** (2 coils) $\rightarrow$ **Pope Reel Air Blow Pipe (`×1`)** — Web tail-transfer air jet onto new spool.
  * *(Note: ~90° primary arm handover rotation is driven by a 4 kW reversing motor `PO-AM` with electromagnetic brake `PO-AM-EB`, not pneumatics.)*

---

### 2.2 Colour Kitchen Pneumatic Valve Boxes (`+F-KT2`, `+F-KT3`, `+F-KT4`)

* **Drawing Reference:** `SLMC-PN-002` Sheet 1/3 (Rev A, 16 Dec 2026) — *Kitchen Air Branch (pipe class `16B10A`, 20# steel)*
* **Naming Convention:** Renamed from SLMC's raw `+F2`, `+F3`, `+F4` tags to **`+F-KT2`**, **`+F-KT3`**, and **`+F-KT4`** so they never collide with Main Line boxes `+F2`, `+F3`, and `+F4`.
* **Control Architecture:** All **24 pneumatic on/off material valves (`OS1–OS24`)** are operated by **220 VAC work + reset solenoids (`YV`)** driven via Kitchen PLC interposing relays **`KA36–KA79`**, with **open/closed limit-switch position feedback (`1#–22#` [E])** wired back to the Kitchen PLC.
* **Recommended Interlock (`SLMC-PN-002`):** Install a **line pressure switch** $\rightarrow$ **Kitchen PLC permissive** on the kitchen air branch (recommended engineering addition; not on original SLMC drawings).

#### Kitchen Box `+F-KT2` (Ground Floor — Drawn as `BOX +F2`)
* **Physical Location:** Ground floor of Colour Kitchen.
* **Relays:** 14 relays from **`KA36–KA79`** group.
* **Valves:** **7 pneumatic on/off valves / 14 coils** (`work + reset`).
* **Exact Box-to-Valve Mapping (including handwritten `YV` tags from `SLMC-PN-002`):**

| Local Box Valve Tag | Process P&ID Valve Tag | Connected Tank / Service | Solenoid Coils | Position Feedback |
| :--- | :--- | :--- | :---: | :--- |
| **`YV1`** *(handwritten)* | **`OS3`** | `OS3` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV2`** *(handwritten)* | **`OS4`** | `OS4` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV3`** *(handwritten)* | **`OS5`** | `OS5` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV4`** *(handwritten)* | **`OS9`** | `OS9` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV5`** *(handwritten)* | **`OS10`** | `OS10` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV6`** *(handwritten)* | **`OS17`** | `OS17` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV7`** *(handwritten)* | **`OS21`** | `OS21` tank / service | 2 (Work + Reset) | Limit switch `n#` |

#### Kitchen Box `+F-KT3` (Second Floor — Drawn as `BOX +F3`)
* **Physical Location:** Second floor of Colour Kitchen.
* **Relays:** 12 relays from **`KA36–KA79`** group.
* **Valves:** **6 pneumatic on/off valves / 12 coils** (`work + reset`).
* **Exact Box-to-Valve Mapping (including handwritten `YV` tags from `SLMC-PN-002`):**

| Local Box Valve Tag | Process P&ID Valve Tag | Connected Tank / Service | Solenoid Coils | Position Feedback |
| :--- | :--- | :--- | :---: | :--- |
| **`YV1`** *(handwritten)* | **`OS1`** | `OS1` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV2`** *(handwritten)* | **`OS2`** | `OS2` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV3`** *(handwritten)* | **`OS6`** | `OS6` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV4`** *(handwritten)* | **`OS7`** | `OS7` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV5`** *(handwritten)* | **`OS8`** | `OS8` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV6`** *(handwritten)* | **`OS22`** | `OS22` tank / service | 2 (Work + Reset) | Limit switch `n#` |

#### Kitchen Box `+F-KT4` (Front of Machine — Drawn as `BOX +F4`)
* **Physical Location:** Front of machine (feeding machine tanks & `BACK2` / `CO4` expansion).
* **Relays:** 18 original relays (`9 × 2`) from **`KA36–KA79`** group, plus **4 relays** for the 2 `BACK2` valves (relays not yet numbered on drawing).
* **Valves:** **11 pneumatic on/off valves (`9 + 2 BACK2`) / 22 coils** (`work + reset`).
* **Exact Box-to-Valve Mapping (including handwritten `YV` tags from `SLMC-PN-002`):**

| Local Box Valve Tag | Process P&ID Valve Tag | Connected Tank / Service | Solenoid Coils | Position Feedback |
| :--- | :--- | :--- | :---: | :--- |
| **`YV1`** *(handwritten)* | **`OS11`** | `OS11` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV2`** *(handwritten)* | **`OS12`** | `OS12` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV3`** *(handwritten)* | **`OS13`** | `OS13` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV4`** *(handwritten)* | **`OS14`** | `OS14` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV5`** *(handwritten)* | **`OS15`** | `OS15` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV6`** *(handwritten)* | **`OS16`** | `OS16` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV7`** *(handwritten)* | **`OS18`** | `OS18` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV8`** *(handwritten)* | **`OS19`** | `OS19` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV9`** *(handwritten)* | **`OS20`** | `OS20` tank / service | 2 (Work + Reset) | Limit switch `n#` |
| **`YV10`** *(handwritten)* | **`OS23`** *(drawn `OS21`)* | `T70101` storage (`BACK2`, renamed per D49) | 2 (Work + Reset) | Limit switch `n#` |
| **`YV11`** *(handwritten)* | **`OS24`** *(drawn `OS22`)* | `T70102` feed (`BACK2`, renamed per D49) | 2 (Work + Reset) | Limit switch `n#` |

---

## 3. Master Pneumatic Users Register (Whole Project)

### 3.1 Web-Path Pneumatic Cylinders (69 Cylinders Total — Site-Verified)

| Line Section / Equipment | Qty | Cylinder Breakdown | Supply Box & Valves | Position Feedback |
| :--- | :---: | :--- | :--- | :--- |
| **Air Knife Station (`CO1`)** | **14** *(7 × 2)* | • Knife swing (3-pos.): **2**<br>• Knife rotate: **2**<br>• Metering-rod lift (threading): **2**<br>• Baffle plate (`挡料板`): **2**<br>• Bypass rod ("push rod"): **2**<br>• Small press rolls (×2 on 1 support): **2**<br>• Colour hopper / chute lift: **2** | **`+M1`** (`YV1–YV7`, 13 coils) | **8 inductive switches** on swing only (`CO1-PN-ZS1…8`) |
| **Blade Coaters (`CO2`, `CO3`, `CO4`, `CO5`)** | **24** *(6 / station)* | Per station (3 double-acting pairs):<br>• Blade beam up/down (OS & DS): **2**<br>• Applicator roll up/down (OS & DS): **2**<br>• Colour hopper/pan up/down (OS & DS): **2** | **`+M2`** (`CO2`)<br>**`+M3`** (`CO3`)<br>**`+M4`** (`CO4`)<br>**`+M5`** (`CO5`)<br>(`YV3–YV5` per box) | **12 inductive switches / coater** (OS/DS up & down limits via `+JXH#`) |
| **Hot-Air Dryer Hoods (11 Hoods)** | **22** *(2 / hood)* | • Hoods `1#–3#` (`CO1`, small): **6**<br>• Hoods `4#–5#` (`CO2`, large): **4**<br>• Hoods `6#–7#` (`CO3`, small): **4**<br>• Hoods `8#–9#` (`CO5`, small): **4**<br>• Hoods `10#–11#` (`CO4`, large): **4** | **`+F1`** (`CO1` 1#–3#, `CO3` 6#–7#)<br>**`+F6`** (`CO2` 4#–5# + spare)<br>**`+F2`** (`CO4` 10#–11#, `CO5` 8#–9#) | **None fitted (`0 DI`)** — overturns SLMC Q8 |
| **Pope Reel (`PO`)** | **6** *(3 × 2)* | • Primary fork arms (OS/DS, Ø16): **2**<br>• Secondary arms (OS/DS, Ø10): **2**<br>• Auto cutter / turn-up beam: **2** *(not on drawings)* | **`+DP2`** (`YV1`, `YV2` hardwired pushbuttons; cutter un-drawn) | None |
| **Threading Rope Loops (`RL1–RL3`)** | **3** *(1 / loop)* | • Rope tensioning / take-up cylinder: **1** each on `RL1`, `RL2`, and `RL3` | Standalone on-frame air (omitted from drawings) | None |
| **Total Web-Path Cylinders** | **69** | | | |

---

### 3.2 Non-Cylinder & Auxiliary Pneumatic Users

| Pneumatic User | Qty | Supply Box / Valve | Function & Control Mode |
| :--- | :---: | :--- | :--- |
| **Colour Kitchen Material Valves (`OS1–OS24`)** | **24** | **`+F-KT2`** (`OS3–5, 9, 10, 17, 21`)<br>**`+F-KT3`** (`OS1, 2, 6–8, 22`)<br>**`+F-KT4`** (`OS11–16, 18–20, 23, 24`) | 220 VAC work + reset solenoids via Kitchen PLC relays `KA36–KA79`, with limit-switch feedback (`1#–22#`). |
| **Felt Tensioner Compensation Cylinders (`FU1`, `FU2`, `FU3`)** | **3** | **`+F4`** $\rightarrow$ `FU1` (`CY1`)<br>**`+F6 YV1`** $\rightarrow$ `FU2` (`CY2`)<br>**`+F5`** $\rightarrow$ `FU3` (`COND`) | Dynamic felt tension compensation (**≤ 3.5 kN/m** dry-wire max). `FU2` has PLC valve in `+F6`; `FU1` (`+F4`) and `FU3` (`+F5`) are standalone manual regulator units. |
| **Felt Auto-Guides** | **3** | **`+F2`** (manual regulator) + on-frame valves | 2 units on `COND` (`FU3`) + 1 unit on `CY1/CY2`; ±50 mm pneumatic rubber-spring auto-correction (outside PLC). |
| **Blade-Holder Clamp / Release** | **4 sets** | **`+M2–+M5` (`YV2`)** | Double-coil PLC valve per coater (2 coils/station, no feedback). Release side is the manifold's `"blade tripping"` fast-unload port. |
| **Metering-Rod Pressure Chambers** | **4 sets** | **`+M2–+M5` (`YV1`)** | Drawn/wired (2 coils/station = 8 coils), **UNUSED** — metering-rod hardware was never supplied. |
| **Coater Air Sprays** | **16 nozzles** *(4 / coater)* | **`+M2–+M5` (`YV6`)** | 2 feed-roll + 2 back-roll cleaning/cooling spray nozzles per station (1 coil/station). |
| **Blade-Loading Air Bags** | **4 air bags** *(1 / coater)* | **`+M2–+M5` (manual regulator)** | Presses blade holder against mechanical stop blocks (6/station). Manual pressure regulator (outside PLC). |
| **Gloss Calender Nip Air Tyres (`GC1`, `GC2`)** | **8 units** *(4 / calender)* | **`+F3`** (`GC1` Nips 1# & 2#)<br>**`+F7`** (`GC2` Nips 3# & 4#) | 3-position double-coil PLC valves (`YV1–YV4` per box). Working nip load: **60–80 kN/m** (max design: **120 kN/m**). |
| **Gloss Calender Duckbill Nozzles (`GC1`, `GC2`)** | **8 nozzles** *(4 / calender)* | **`+F3`** & **`+F7`** (manual hand valves) | Press-roll rubber-surface cooling / anti-wrap air jets (2 on each side of each soft roll). Outside PLC. |
| **Pope Reel Blow Pipe** | **1 unit** | **`+DP2` (`YV3`)** | Web tail-transfer air jet onto spool; 2-coil valve hardwired to `+DP2` pushbuttons. |
| **Coating-Line Unwinder & Splicer** | **2 systems** | Standalone on-frame pneumatics | Multi-point pneumatic web-tension brake + 4"/6" expanding core chucks (under Delta DVP40ES2 PLC); flying splicer under DirectLOGIC DL205 PLC. |
| **QCS-HS Scanner (`MianYang TOC`)** | **1 system** | Dedicated `AIN` instrument-air line | Requires **>10 m³/h** clean, dry instrument air at **6 bar** for sensor head air-wipe/cooling. |

*(Excluded / Non-Pneumatic Note: The **Rewinder `SHL2249-2`** is a self-contained out-of-scope machine; the **6 scraper beams** on `COND` and `GC1/GC2` use manual handwheels and 0.4 kW oscillation motors with **no pneumatics**.)*

---

## 4. Safety Interlocks, Naming Traps & Commissioning Checklist

### 4.1 Critical Naming & Mapping Rules
1. **Kitchen vs. Main Line `+F` Boxes:** Always write Kitchen boxes as **`+F-KT2`**, **`+F-KT3`**, and **`+F-KT4`**. Main Line `+F` boxes are **`+F1`–`+F7`** (`+F1` = `CO1`+`CO3` hoods, `+F2` = `CO4`+`CO5` hoods + guide regulator, `+F3` = `GC1`, `+F4` = `FU1` tensioner, `+F5` = `FU3` tensioner, `+F6` = `CO2` hoods + `FU2` tensioner, `+F7` = `GC2`).
2. **Coater Box Numbering:** `+M1` = `CO1`, `+M2` = `CO2`, `+M3` = `CO3`, **`+M4` = `CO4`**, and **`+M5` = `CO5`**. (Watch out when cross-referencing KTE's old wire labels where `CO4`/`CO5` were swapped.)
3. **Hood Fan Numbers vs. Hood Numbers:** Hot fan `1#` serves Hood `4#` (`CO2-HF1`), while fans `3#–5#` serve Hoods `1#–3#` (`CO1-HF1..3`). Always pair hood lift valves with temperature/fan loops by **functional tag (`CO#-HF#`)**, never by raw number.

### 4.2 Recommended Safety & Process Interlocks
* **Dryer Hoods (`+F1`, `+F2`, `+F6`):** Because all 11 dryer hoods have **no position switches (`0 DI`)**, implement stroke timers in PLC logic and interlock hood lift with circulation fan OFF (`CO#-HF#`), cool-down timer, and steam valve closed (`CO#-HE#-SV`), or retrofit proximity switches.
* **Blade Coaters (`+M2–+M5`):** Because engage cylinders (`YV3–YV5`) are double-acting, loss of plant air leaves a loaded blade against the web. Add a **main air-header pressure switch permissive** and verify an accumulator/check-valve reserve on the `YV2` fast-unload (`"blade tripping"`) circuit. Leave `YV1` de-energized permanently.
* **Colour Kitchen (`+F-KT2`–`+F-KT4`):** Install the recommended **air-branch pressure switch permissive** (`SLMC-PN-002`) into the Kitchen PLC so batch transfer sequences pause safely if air pressure drops.

### 4.3 Open Site Verification Items
* [ ] Confirm physical `GC2` OS/DS hose connections on `+F7` (`YV1–YV4` order was scrambled on the KTE drawing).
* [ ] Confirm physical actuation of Pope-reel `YV2` secondary arms (pneumatic on `+DP2` vs. hydraulic in 2022 proposal) and trace the un-drawn 2-cylinder cutter beam air supply.
* [ ] Verify exhaust flow-control regulator settings on all 24 blade-coater engage cylinders so engagement onto mechanical stops is cushioned.
* [ ] Confirm `OS23` (`T70101`) / `OS24` (`T70102`) re-tagging and `1#–22#` limit-switch wiring in `+F-KT2`–`+F-KT4`.
* [ ] Reconcile SLMC's compressed-air flow requirement (**6 m³/min** vs. **10 m³/min**) before finalizing compressor/receiver capacity.