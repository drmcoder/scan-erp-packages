# garment-smv-calculator

> SMV (Standard Minute Value) calculator for the garment industry. Formula: **SMV = Basic Time × (1 + Allowance%)**. Built and used in production by [Scan ERP](https://scanerp.pro/).

[![npm version](https://img.shields.io/npm/v/garment-smv-calculator.svg)](https://www.npmjs.com/package/garment-smv-calculator)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Install

```bash
npm install garment-smv-calculator
```

## Usage

```javascript
const { calculateSMV } = require('garment-smv-calculator');

// Calculate SMV for a sewing operation
const smv = calculateSMV({
  observedTimeSeconds: 18,        // From stopwatch observation
  performanceRating: 1.05,        // Westinghouse rating (skilled at 105%)
  allowancePercent: 0.30,         // 30% (personal + fatigue + delay)
});

console.log(`SMV: ${smv.toFixed(2)} minutes per piece`);
// → SMV: 0.41 minutes per piece
```

## API

### `calculateSMV({ observedTimeSeconds, performanceRating, allowancePercent })`
Returns SMV in minutes per piece.

### `calculateHourlyCapacity({ smvMinutes, efficiencyPercent })`
Returns expected hourly piece output based on SMV and operator efficiency.

### `calculateSMVFromTarget({ targetPiecesPerHour, efficiencyPercent })`
Reverse calculation — given a target hourly output, what SMV is required?

### `performanceRatingFromWestinghouse({ skill, effort, conditions, consistency })`
Calculate performance rating using the Westinghouse 4-factor system.

## Background

SMV is the foundation metric for piece-rate wage calculation in CMT garment factories. Without accurate SMV, every downstream calculation (operator wages, line capacity, CMT pricing) produces wrong numbers.

Read the complete guide: [SAM & SMV Formula in Garment Industry](https://scanerp.pro/blog/sam-smv-calculation-garment-industry.html)

## Related Reading

- [How to Calculate SMV: Stopwatch Method](https://scanerp.pro/blog/how-to-calculate-smv-stopwatch-method-garment-industry.html)
- [SMV Calculation Software Comparison](https://scanerp.pro/blog/smv-calculation-software-garment-industry.html)
- [SAM Values Reference Table](https://scanerp.pro/blog/sam-values-basic-garments-reference-table.html)
- [SMV Costing for CMT Pricing](https://scanerp.pro/blog/smv-costing-cmt-pricing-garment-factory.html)

## Used By

- [Scan ERP](https://scanerp.pro/) — QR-based ERP for CMT garment factories
- [scan-erp-packages](https://github.com/drmcoder/scan-erp-packages) — Open-source CMT factory utilities

## License

MIT — Built by [Santosh Rijal](https://github.com/drmcoder)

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
