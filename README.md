# JLCPCB KiCad Stackup: JLC04161H-7628

KiCad board stackup preset and notes for a **JLCPCB 4-layer, 1.6 mm, controlled-impedance PCB** using the **JLC04161H-7628** stackup.

## Purpose

This repository stores KiCad stackup reference files for JLCPCB controlled-impedance PCB designs.  
Use the included `.kicad_pcb` template or stackup notes as a reference when configuring **Board Setup → Board Stackup → Physical Stackup** in KiCad.

## Stackup summary

| Layer | Type | Thickness | Material | Dielectric constant | Loss tangent | Suggested function |
|---|---:|---:|---|---:|---:|---|
| F.Silkscreen | Top silk screen | — | — | — | — | Top silkscreen |
| F.Paste | Top solder paste | — | — | — | — | Top paste |
| F.Mask | Top solder mask | 0.01 mm | — | 3.3 | 0 | Top solder mask |
| F.Cu | Copper | 0.035 mm | Copper | — | — | L1 signal / components / RF / USB |
| Dielectric 1 | Prepreg | 0.2104 mm | FR4 | 4.4 | 0.02 | 7628 prepreg |
| In1.Cu | Copper | 0.0152 mm | Copper | — | — | L2 solid GND plane |
| Dielectric 2 | Core | 1.065 mm | FR4 | 4.4 | 0.02 | FR4 core |
| In2.Cu | Copper | 0.0152 mm | Copper | — | — | L3 power plane: +3V3, +5V, VBAT |
| Dielectric 3 | Prepreg | 0.2104 mm | FR4 | 4.4 | 0.02 | 7628 prepreg |
| B.Cu | Copper | 0.035 mm | Copper | — | — | L4 signal / low-speed routing |
| B.Mask | Bottom solder mask | 0.01 mm | — | 3.3 | 0 | Bottom solder mask |
| B.Paste | Bottom solder paste | — | — | — | — | Bottom paste |
| B.Silkscreen | Bottom silk screen | — | — | — | — | Bottom silkscreen |

## Manufacturing options

| Setting | Value |
|---|---|
| PCB manufacturer | JLCPCB |
| Stackup name | JLC04161H-7628 |
| Layers | 4 |
| Nominal board thickness | 1.6 mm |
| Surface finish | ENIG |
| Controlled impedance | Yes |

## Recommended layer usage

```text
L1 / F.Cu:    Signal, components, RF, USB
L2 / In1.Cu:  Solid GND plane
L3 / In2.Cu:  Power planes: +3V3, +5V, VBAT
L4 / B.Cu:    Signal and low-speed routing
```

For best signal integrity, keep **L2 as a continuous ground plane**. Avoid splitting the ground plane under USB, RF, crystal, SPI, and fast digital traces.

## Conservative KiCad design rules

These values are intentionally conservative and should be easy for JLCPCB to manufacture.

| Rule | Recommended value |
|---|---:|
| Minimum track width | 12 mil / 0.305 mm |
| Minimum clearance | 36 mil / 0.914 mm, if using 3× trace-width spacing |
| Minimum via drill | 0.30 mm |
| Preferred via diameter | 0.70 mm |
| Minimum annular ring | 0.20 mm |
| Minimum edge clearance | 0.30 mm |

## KiCad import workflow

KiCad imports board settings from another board file, not from this text file.

```text
PCB Editor → File → Board Setup → Import Settings from Another Board...
```

Select a `.kicad_pcb` template file that contains this stackup.

The exported `.txt` stackup is mainly useful for documentation, review, and README files.

## Original KiCad stackup export

```text
layer "F.Silkscreen" type "Top Silk Screen" Color "Not specified" Material "Not specified"
layer "F.Paste" type "Top Solder Paste"
layer "F.Mask" type "Top Solder Mask" Color "Not specified" Thickness 0.01 mm Material "Not specified" EpsilonR 3.3 LossTg 0
layer "F.Cu" type "copper" Thickness 0.035 mm
layer "Dielectric 1" type "prepreg"
  sublayer "1/1" Color "Not specified" Thickness 0.2104 mm Material "FR4" EpsilonR 4.4 LossTg 0.02
layer "In1.Cu" type "copper" Thickness 0.0152 mm
layer "Dielectric 2" type "core"
  sublayer "1/1" Color "Not specified" Thickness 1.065 mm Material "FR4" EpsilonR 4.4 LossTg 0.02
layer "In2.Cu" type "copper" Thickness 0.0152 mm
layer "Dielectric 3" type "prepreg"
  sublayer "1/1" Color "Not specified" Thickness 0.2104 mm Material "FR4" EpsilonR 4.4 LossTg 0.02
layer "B.Cu" type "copper" Thickness 0.035 mm
layer "B.Mask" type "Bottom Solder Mask" Color "Not specified" Thickness 0.01 mm Material "Not specified" EpsilonR 3.3 LossTg 0
layer "B.Paste" type "Bottom Solder Paste"
layer "B.Silkscreen" type "Bottom Silk Screen" Color "Not specified" Material "Not specified"
Finish "ENIG" Option "Impedance Controlled"
```
