# PCBA — parts for having the main board assembled at JLCPCB

> [!WARNING]
> **UNTESTED. IF YOU ORDER THIS BOARD, IT MAY NOT WORK.**
>
> This is for someone who wants the main board assembled by a factory instead of soldering it by hand. You do so at your own risk:
>
> - **Never ordered:** no factory-assembled board has been made.
> - **Never tested:** nothing here has been run on hardware.
> - **Not verified by a person:** "verified" means a part was compared with its datasheet or drawing. No human has reviewed or signed off that work.
> - **Not ready to upload:** the schematic has no LCSC numbers, there is no BOM or placement file, and one jack footprint and the parts under *Open* are unresolved.
> - **Firmware:** there is no rev 2 pin profile yet, so a default build does not match this board.

The design is the hand-built [main board rev 2](../main/README.md); this file
only says which parts a factory would fit. The decision is
[D-49](../../docs/DECISIONS.md). Catalogue numbers are LCSC.

## Verified

Datasheet or drawing read on 2026-10-06 for rev 1. For rev 2 the footprints of
`J4`, `J7` and the optocouplers were confirmed unchanged, and pinouts were
checked against the rev 2 netlist.

| Ref | Part | LCSC | Note |
|---|---|---|---|
| U1 | ESP32-S3-WROOM-1-N16R8 | C2913202 | the firmware needs this variant; pin 13 = USB_D−, 14 = USB_D+ |
| U2 | PCM5102APWR | C107671 | standard TSSOP-20 |
| U3–U5, U7, U8 | LTV-847S | C114599 | pads within 0.39 mm |
| U6 | AMS1117-3.3 | C6186 | SOT-223 |
| U9 | SN74AHCT1G125DBVR | C7484 | LED level shifter |
| U10 | W5500 | C32843 | |
| U12 | USBLC6-2SC6 | C7519 | pins 1/6 line 1, 3/4 line 2, 2 GND, 5 VBUS |
| J4 | TYPE-C-31-M-12 | C165948 | pads within 0.15 mm |
| J7 | PJ-320A (XKB) | C2884926 | pads within 0.53 mm on the sleeve pin |
| FB1 | BLM21PG221SN1D | C85840 | 2 A; the schematic only says "FerriteBead" |
| R26, R27 | 5.1 kΩ | C23186 | |
| C14 | 22 µF 6.3 V X5R 0603 | C59461 | |

## Looked up, not verified

Found in the JLCPCB catalogue on 2026-12-27. No datasheet was read and no
footprint compared.

| Ref | Part | LCSC | Note |
|---|---|---|---|
| U11 | Pulse J0026D21BNL, the designer's jack | C455445 | only 39 in stock |
| Y1 | 25 MHz crystal, 12 pF, 3225 | C9006 | the board has 18 pF load capacitors |
| D8 | WS2812B-V6 5050 | C52917433 | |
| D2, D3 | red LED 0603 | C2286 | |
| SW2, SW3 | PTS645SM43SMTR92 | C221880 | |
| FB2 | BLM18PG121SN1D, 120 Ω | C14709 | substitute: the schematic's CBM03YTAG121 was not found |
| C49 | 1 nF 2 kV 1206 | C9196 | |
| resistors | 165 Ω ×16, 750 Ω, 12.4 kΩ | C49196867, C23241, C2930060 | extended parts, so a feeder fee each |
| resistors | every other value | basic library | |

## Open — resolve before ordering

| Ref | Question | Who |
|---|---|---|
| J1–J3, J6, J8 | The footprint has 2.54 mm between pin rows and Ø2.4 mm pegs 15 mm apart. The stocked jack checked, Ckmtw R-RJ45R08P-A004 (C385834), has 1.78 mm rows and Ø3.25 mm pegs 12.7 mm apart, so it **does not fit**. Which jack is fitted on the hand-built board? Otherwise the footprint has to change | designer |
| L2 | 470 µH sits in series with the DAC's analog supply. Stocked 1210 parts of that value are 22–40 Ω; at the PCM5102A's typical 11–22 mA that drops about 0.25–0.9 V, which can take it below its 3.0 V minimum (calculated, not measured). Should this be a ferrite bead? | designer |
| D1, D4–D6 | Which green 0603 LED | — |
| J5, J9, capacitors | Not looked up yet | — |

## Quote

There is no quote for rev 2. JLCPCB quoted $170.63 on 2026-10-06 for 5 boards,
2 assembled, using the **rev 1** Gerbers and parts list, before shipping and
VAT. Treat it only as a rough size.

## Fallback for the Ethernet jack

If the Pulse jack runs out: HanRun HR911105A (C12074) was compared with its
datasheet (rev A/2). Its pins differ (P4 TX centre tap, P5 RX centre tap,
P3 RD+, P6 RD−), so it needs a schematic and footprint change.
