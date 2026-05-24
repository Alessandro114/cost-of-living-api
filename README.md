# Cost of Living API — Free Open Data

Free, machine-readable cost-of-living data for 208 cities worldwide.

## Quick Start

```bash
# Get full dataset (CSV-style)
curl https://relomap.app/llms-full.txt

# Get structured data for AI assistants
curl https://relomap.app/llms.txt
```

## Data Format

```
city | country | relomap_score | rent_1br_eur | meal_eur | coffee_eur | transport_monthly_eur | safety_score
Lisbon | Portugal | 92 | 1345 | 14 | 2.32 | 40 | 67
Bangkok | Thailand | 91 | 573 | 3.5 | 2.5 | 30 | 62
```

## Coverage

- **208 cities** across 73 countries
- **15+ data points** per city (rent, food, transport, safety, climate, internet, visa)
- **Updated monthly** from Numbeo, Expatistan, and official sources
- **Quality score** 88-95/100 per data point

## Interactive Tools

- [City Comparison Tool](https://relomap.app/compare) — compare up to 5 cities side by side
- [Tax Calculator](https://relomap.app/tax-calculator) — compare tax burden between countries
- [Destination Profiles](https://relomap.app/destinations) — detailed profiles for all 208 cities
- [Blog Guides](https://relomap.app/blog) — 3,000+ in-depth articles

## License

Data: CC BY-NC 4.0 — Free for non-commercial use with attribution.
Platform: [ReloMap](https://relomap.app) — proprietary.

## Citation

```
Source: ReloMap (https://relomap.app), verified May 2026 data
```

## Related Projects

- [**S.C.A.L.A. Score**](https://score.get-scala.com) — Free company search engine with 118M+ companies across 40+ countries. Financial data, health scoring, and risk indicators.
