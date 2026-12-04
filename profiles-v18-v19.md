# Tunder Database: SkyPanel and Creamsource
Both new feeds add the same 65 profiles, preserving the previous entries and identifiers. No existing feed URL was overwritten.

- **v18 (913 modes)** extends v16 and validates with Tunder 25216.
- **v19 (942 modes)** extends v17 and also includes the 29 Aputure modes that require the Aputure encoder changes. Use v18 on 25216.

## ARRI: 18 entries
- SkyPanel Classic S30-C, S60-C, S120-C and S360-C: **Modes 1, 2 and 4** (12, 7 and 9 slots, respectively), with Extended Color Control (ECC) off. The two older family-wide IDs remain in place.
- SkyPanel S30-RP and S60-RP: **Modes 1, 2 and 3** (5, 6 and 6 slots). These are dimmer personalities, not RGBW.
- Fan, preset, reserved and strobe slots are present in the footprint but are held at zero (fixture fan menu, no preset action, strobe off). See [ARRI SkyPanel DMX Protocol FW 4.4](https://www.arri.com/resource/blob/65958/25350975b94a164ef97cb22e4d5eb9fe/skypanel-dmx-protocol-specification-v4-4-data.pdf).

## Creamsource: 47 entries
- **Vortex2 / 2S, 4 / 4S, 8 / 8S, 24 / 24S**: standard **Modes 1, 2, 4 and 7** (10, 5, 7 and 8 slots) for CreamOS 3.1, with the six existing matching Vortex4/Vortex8 records retained. Fan/Control slots are held at zero (Auto / No Changes).
- All eight Vortex models also get **Mode 64 Multi-Zone RGBW Bare, 8-bit**: 8/16/32/96 slots for 2/4/8/24 zones. This mode has no physical master dimmer channel; the console scales RGBW output by its level. The entries use Tunder's GDTF-native RGBW subset; the per-zone channel description was generated from the manufacturer chart and checked through Tunder's GDTF XML parser. It is not a vendor GDTF file. Verify physical zone orientation on site. [Official Vortex DMX 3.1 Rev B](https://knowledge.creamsource.com/hubfs/Vortex%20DMX%20Tabels%20V3.1%20RevB-2.pdf#page=8)
- **Micro Colour**: scenarios 1, 2, 4 and 7. [Micro Colour chart](https://knowledge.creamsource.com/micro-dmx-charts)
- **Micro Bender, Mini+ Bender, Doppio+ Bender**: Scenario 1 (2700–6500 K, two slots). [Legacy charts](https://creamsource.com/wp-content/downloads/manuals/Combined-DMX-tables-for-all-Creamsource-Products.pdf)
- **Sky and SpaceX**: scenarios 2, 4 and 7. SpaceX has one additional fan slot set to Auto. [Sky/SpaceX DMX v2.0](https://knowledge.creamsource.com/spacex-dmx-tables)

No app build, icon change, or hardware test is part of this feed release. Match the mode, firmware and footprint before testing at zero level. ARRI Pro and X, C3, Vortex 16-bit pixel colour modes, and firmware-specific or ambiguous personalities are not included. They require exact verified maps and/or a renderer that supports their slot structure.
