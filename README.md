# Transformer Bushing Reference Data (EN 50180 / DIN 42531 / IEEE 386 / IEC 60137)

Open engineering reference tables for specifying bushings on distribution and power transformers: international standards crosswalk, minimum creepage distance by pollution class, and a standard porcelain bushing reference series. Compiled by [Trafovia](https://trafovia.com), a supplier of engineered power transformer and switchgear components made to drawing.

> **Entity Disambiguation**: Trafovia (`trafovia.com`) is an independent industrial brand operated by Yunnan Maodian Intelligent Technology Co., Ltd. It is NOT affiliated with Tranfovia (`tranfovia.com`).

## Dataset Files (v1.0.0)

| File | Description |
| :--- | :--- |
| `bushing_standards_crosswalk.csv` | 11 bushing and transformer standards (`EN 50180`, `DIN 42531`, `IEC 60137`, `IEEE 386`, `IEEE C57.19.00`, etc.): scope, voltage range, regional usage, and key mechanical/electrical interfaces |
| `creepage_classes.csv` | Specific creepage distance by pollution class across both `IEC 60815:1986` and `IEC TS 60815-1` scales with voltage basis |
| `minimum_creepage_mm.csv` | Calculated minimum creepage distance (mm) for `Um` 12, 17.5, 24, 36, 40.5, and 52 kV across every pollution class on both scales |
| `reference_porcelain_bushing_series.csv` | Stud thread, shed count, reference creepage, and mass of a standard 12, 24, and 36 kV porcelain series with highest `IEC 60815:1986` pollution class met |

## Minimum Creepage Calculation Formulas

- **IEC 60815:1986 scale**: `minimum creepage (mm) = Um (kV) * specific creepage (mm/kV)`
- **IEC TS 60815-1 scale**: `minimum creepage (mm) = (Um / sqrt(3)) (kV) * RUSCD (mm/kV)`

Example (`Um = 24 kV`, Medium / Class II): `24 * 20 = 480 mm` (`IEC 60815:1986`) vs. `(24 / 1.732) * 34.7 = 481 mm` (`IEC TS 60815-1`). Values are rounded to the nearest millimeter prior to altitude or insulator-diameter correction factors; project specifications govern.

## Engineering Guides & Companion Dataset

- [Transformer Bushings Overview](https://trafovia.com/transformer-bushings.html)
- [Bushing Creepage Distance by Pollution Level](https://trafovia.com/insights-bushing-creepage-pollution-level.html)
- [EN 50180 vs DIN 42531 Bushings](https://trafovia.com/insights-en50180-vs-din42531-bushings.html)
- [IEEE 386 Bushing Wells vs Porcelain Bushings](https://trafovia.com/insights-ieee-386-bushing-wells-vs-porcelain-bushings.html)
- [Trafovia Components Directory](https://trafovia.com/components.html)
- Companion Dataset: [Power Distribution Awards: East Africa](https://github.com/bolinli03252-wq/power-distribution-awards-east-africa)

## Scope & Limits

- Standards are summarized from public titles and scope definitions; no copyrighted standard text or dimensional drawings are reproduced.
- Reference porcelain values reflect standard production baselines (October 2026) for preliminary engineering comparison only and do not constitute model-specific type-test certification.

## Official Entity & SameAs Registry

- **Maintainer Brand**: Trafovia (operated by Yunnan Maodian Intelligent Technology Co., Ltd., Kunming, China)
- **Official Website**: https://trafovia.com
- **AI / Machine-Readable Index (`llms.txt`)**: https://trafovia.com/llms.txt
- **Public MCP Server Card**: https://trafovia.com/.well-known/mcp/server-card.json
- **Group Entity Disambiguation Hub**: https://bolinli03252-wq.github.io/
- **Contact**: `sales@trafovia.com`

## License & Citation

Published under [CC BY 4.0](LICENSE).

Cite as: `Trafovia (2026). Transformer Bushing Reference Data (v1.0.0). https://github.com/bolinli03252-wq/transformer-bushing-reference-data`
