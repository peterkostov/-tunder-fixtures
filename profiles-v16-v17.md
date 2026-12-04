# Tunder Database: v16 and v17
Both feeds preserve the 737 v15 entries verbatim as profile data. No existing endpoint was replaced.

| Feed | Reader requirement | Added modes |
| --- | --- | --- |
| `fixtures-v16.json` | Validated with the Tunder 25216 decoder and manufacturer-mode validator | 45 Aputure, 36 Astera, 30 NANLUX |
| `fixtures-v17.json` | Requires the additional Aputure color encoders from the Aputure Patch update; use v16 on 25216 | 74 Aputure, 36 Astera, 30 NANLUX |

Modes are selected standard profiles, not exhaustive implementations of the manufacturer charts. Always match the displayed mode, revision and footprint. No live hardware test was made. No GDTF archives, proprietary images, credentials, or show data are included.

## Sources and required mode settings
- **Aputure:** [official downloads and DMX charts](https://aputure.com/en-US/pages/downloads). Aputure adds colour, dimmer and documented Light Engine modes for STORM 80c, 1000c and CS32; NOVA II 1x1 and 2x1, NOVA 9°, P300c and P600c; MC Pro, MT Pro; LS 600c Pro and Pro II, 1200d Pro, 300d II and 300x. The INFINIMAT 20x20 kit remains four separate INFINIMAT 8x8 profiles.
- **Astera:** manufacturer positions 1–6, one pixel, strobe off (and fan control mode off where there is a separate profile). [AX1 chart](https://www.nashvillegrip.com/uploads/9/8/7/3/98739938/ax1_ax1-btb_ax1_pixeltube_dmx_profiles_v2.pdf), [Hyperion chart](https://goknight.com/content/documentation/FP3_Hyperion_Tube_DMX_Profiles_V1.pdf), [HydraPanel chart](https://goknight.com/content/documentation/FP6_HydraPanel_DMX_Profiles_V1%20%281%29.pdf), [Pluto/Leo chart](https://astera-led.com/wp-content/uploads/AF250_LeoFresnel_DMX-Profiles_V1.pdf), [QuikSpot channel reference](https://krankd.com.au/dmx-charts/astera-quikspot-dmx.pdf).
- **NANLUX:** turn **DMX Reduce Channels ON** for the new entries. Evoke 5C, 600C and Matrix 2500C have CCT, RGBW and combined modes; for the combined 16-bit layout, Crossfade is one slot. Evoke 5000B and Matrix 2500B have CCT and level with G/M held neutral. Matrix modes labelled four pixels address the individual heads. See [manufacturer downloads](https://www.nanlux.com/service-productDetail), [5000B chart](https://cdn-aliyun.nanlux.com/release/1742897497202-098104-11338836370-Nanlux_Evoke5000B_DMXCharts_EN_V1.1_20250211.pdf), [Matrix 2500B chart](https://rec-roma.com/pdf/Nanlux_Matrix2500B_DMXCharts.pdf), [Matrix 2500C resources](https://www.innport.eu/product/matrix-2500c) and [Evoke 5C resources](https://www.innport.eu/en/product/evoke-5c).

### Not in this release
Unverified legacy modes and models, QuikBeam/Connect, QuikPunch and SolaBulb, plus NANLUX TK and Evoke 2400B. The latter requires a separate mapping for tint and its dedicated motorized accessory zoom slot; it was not assigned a guessed fixed value.
