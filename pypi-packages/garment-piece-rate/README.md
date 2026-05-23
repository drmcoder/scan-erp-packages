# garment-piece-rate

> Piece-rate wage calculator for CMT garment factories. Built and used in production by [Scan ERP](https://scanerp.pro/).

[![PyPI version](https://img.shields.io/pypi/v/garment-piece-rate.svg)](https://pypi.org/project/garment-piece-rate/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Install

```bash
pip install garment-piece-rate
```

## Usage

```python
from garment_piece_rate import calculate_piece_rate

result = calculate_piece_rate(
    pieces=250,
    rate_per_piece=2.50,
    skill_level="expert",
    quality_score=95,
    efficiency_percent=110,
    machine_type="OVERLOCK_5THREAD",
)
print(result)
# {
#   'gross': 906.95,
#   'breakdown': { 'base': 781.25, 'machine_bonus': 39.06, 'efficiency_bonus': 78.13, ... }
# }
```

## Formula

```
adjusted_rate    = rate_per_piece × skill_multiplier
base             = pieces × adjusted_rate
machine_bonus    = base × machine_complexity_bonus[machine_type]
efficiency_bonus = base × 0.05 (if 100-109%) OR base × 0.10 (if 110%+)
quality_penalty  = base × (quality_threshold − quality_score) / 100  [if score below threshold]

gross = base + machine_bonus + efficiency_bonus − quality_penalty
```

## Background

Piece-rate calculation is the core wage formula in CMT garment factories. Without automation, supervisor judgment causes 5-15% of wages to be disputed each month. This package implements the formula used by [Scan ERP](https://scanerp.pro/) which has automated piece-rate for 115,370+ pieces in production.

## Related Reading

- [Piece Rate Calculation Software for Garment Factories](https://scanerp.pro/blog/piece-rate-payment-calculation-garment-factory.html)
- [Piece Rate Disputes in Garment Factory](https://scanerp.pro/blog/piece-rate-disputes-garment-factory.html)
- [SAM & SMV Formula in Garment Industry](https://scanerp.pro/blog/sam-smv-calculation-garment-industry.html)

## License

MIT — Built by [Santosh Rijal](https://github.com/drmcoder) of [Scan ERP](https://scanerp.pro/)

## Related Packages — Scan ERP Garment Toolkit

Part of the [Scan ERP open-source garment toolkit](https://scanerp.pro) — production-tested utilities for CMT factory operations, all MIT licensed:

- [aql-sample-size](https://github.com/drmcoder/aql-sample-size) — ISO 2859-1 sample-size lookup (zero-dependency data library)
- [garment-aql-calculator](https://www.npmjs.com/package/garment-aql-calculator) — Full AQL inspection decision engine with pass/fail logic
- [garment-bundle-id](https://www.npmjs.com/package/garment-bundle-id) — Bundle QR code generator + parser (STYLE-LOT-COLOR-SIZE-BUNDLE# format)
- [garment-cmt-cost](https://www.npmjs.com/package/garment-cmt-cost) — CMT cost calculator with 13-country CPM comparison
- [garment-dhu-calculator](https://www.npmjs.com/package/garment-dhu-calculator) — Defects Per Hundred Units with defect-type breakdown + multi-checker aggregation
- [garment-fabric-consumption](https://www.npmjs.com/package/garment-fabric-consumption) — Fabric consumption (knit GSM × area, woven marker length)
- [garment-line-efficiency](https://www.npmjs.com/package/garment-line-efficiency) — Line efficiency, target output, line balance / bottleneck detection
- [garment-piece-rate](https://www.npmjs.com/package/garment-piece-rate) — Piece-rate earnings calculator with bonuses and overtime
- [garment-smv-calculator](https://www.npmjs.com/package/garment-smv-calculator) — Stopwatch SMV/SAM with Westinghouse performance rating

See the curated [awesome-garment-erp](https://github.com/drmcoder/awesome-garment-erp) list for the full Scan ERP ecosystem, or visit [scanerp.pro](https://scanerp.pro) for the production garment manufacturing ERP this toolkit powers.
