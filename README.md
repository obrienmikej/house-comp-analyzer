# house-comp-analyzer

A [Claude Code](https://claude.com/claude-code) skill that produces a decision-grade Comparative Market Analysis (CMA) for a single-family home: comp selection, line-item adjustment grid, $/sqft cross-check, value stack, final valuation vs. list price, offer strategy, and an auto-generated PDF report.

## Install

```bash
git clone git@github.com:obrienmikej/house-comp-analyzer.git ~/.claude/skills/house-comp-analyzer
```

Then in Claude Code, give it an address or Zillow/Redfin link (e.g. "run comps on …") or type `/house-comp-analyzer`.

## Requirements

- Python with `reportlab`, `Pillow`, `requests` (installed by the skill for PDF generation)

> Not a licensed appraisal. Verify with a local agent before making an offer.
