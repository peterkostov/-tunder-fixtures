# Tunder Database v20 — ARRI compatible pack

Based on the v18 catalog (913 unmodified entries), plus 19 ARRI profiles: 932 total. This is the 25217-compatible line, not a merge of the decoder-dependent Aputure additions from v19. Older URLs and files are unchanged.

| Models | Exact profiles | DMX slots | Primary source |
|---|---|---|---|
| L5-C Plus, L7-C Plus | 1 CCT/RGBW, 2 CCT, 4 RGBW, 8-bit, ECC off | 12 / 7 / 9 | [ARRI L-Series Plus DMX v4.4, §§2.5/2.6/2.8](https://www.arri.com/resource/blob/381308/ddc7ea24b1c45e4a9195cbf3a08326b0/arri-l-series-plus-dmx-protocol-data.pdf) |
| L5-C, L7-C | 1 White/RGBW, 2 White, 4 RGBW, 8-bit, DMX v3.3 | 8 / 3 / 5 | [ARRI L-Series DMX v3.3, pp. 6–8](https://www.arri.com/resource/blob/65924/b4a2bc940bc5a774f0b07a4cacf9600d/l-series-dmx-protocol-specification-v3-3-data.pdf) |
| L10-C | Same three DMX modes, specifically DMX v3.4 | 8 / 3 / 5 | [ARRI L-Series DMX v3.4, pp. 6–8](https://www.arri.com/resource/blob/65926/3b71e4fe69caea09f657fa8d599a55ab/l-series-dmx-protocol-specification-v3-4-data.pdf) |
| L7-T (fixed tungsten LED) | 1 dimmer 8-bit, 2 dimmer 16-bit, 3 dimmer coarse/fine | 1 / 2 / 2 | [ARRI L-Series DMX v3.3, pp. 2–3](https://www.arri.com/resource/blob/65924/b4a2bc940bc5a774f0b07a4cacf9600d/l-series-dmx-protocol-specification-v3-3-data.pdf), [ARRI RDM v4.7, p. 5](https://www.arri.com/resource/blob/31234/a59ee38277b05498ce19c854e2723749/l5-0022933-arri-l-series-and-skypanel-rdm-protocol-specification-v4-4-data.pdf#page=5) |
| SkyPanel X21 (one module only) | S60-C Legacy Mode 1, 8-bit, ECC off; not X native Mode 1 | 12 | [ARRI X compatibility](https://www.arri.com/en/lighting/led-panel-lights/skypanel-x/tech-data), [Classic DMX v4.4, p. 9](https://www.arri.com/resource/blob/65958/25350975b94a164ef97cb22e4d5eb9fe/skypanel-dmx-protocol-specification-v4-4-data.pdf#page=9) |

Fan/preset/strobe/reserved bytes in the Plus and X21 legacy layouts remain at zero. Verify exact selected mode, protocol version and occupied addresses before applying any profile. Older L-Series layouts are explicitly for DMX v3.x, not v4.x. The X21 Legacy profile does not expose pixel zones.

S60 Pro, X native/multi-array, Orbiter, Omnibar, BroadCaster, L-Series DT/TT, and additional 16-bit/HSI/XY/FX modes are not included. They require independently verified tables and/or additional encoding or layout support. No copyrighted drawings, GDTF archives or icons are included. Software validation does not substitute for testing on a physical fixture.
