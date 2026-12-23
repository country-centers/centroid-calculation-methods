# Centroid Calculation Methods

> **Academic documentation of the Area-Weighted Centroid (AWC) algorithm for computing geographic centers of countries and regions.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Overview

This repository documents the mathematical and computational methods used to calculate
geographic centers (centroids) of sovereign countries and administrative regions.

## Area-Weighted Centroid (AWC)

The AWC algorithm computes a polygon's geometric center by weighting each infinitesimal
area element proportionally to its share of the total polygon area.

### Shoelace Formula

```
Area = Σ (xᵢ × yᵢ₊₁ - xᵢ₊₁ × yᵢ) / 2

Cx = Σ [(xᵢ + xᵢ₊₁) × (xᵢ × yᵢ₊₁ - xᵢ₊₁ × yᵢ)] / (6 × Area)
Cy = Σ [(yᵢ + yᵢ₊₁) × (xᵢ × yᵢ₊₁ - xᵢ₊₁ × yᵢ)] / (6 × Area)
```

### MultiPolygon Handling

For countries with multiple polygons (islands, exclaves):

```
Total_Center = Σ (Polygon_Area × Polygon_Center) / Total_Area
```

## Comparison of Methods

| Method | Pros | Cons |
|---|---|---|
| **Area-Weighted Centroid** | Shape-sensitive, accurate for complex polygons | May fall outside concave polygons |
| Visual Center (Pole of Inaccessibility) | Always inside polygon | Computationally expensive |
| Simple Mean of Coordinates | Fast | Incorrect for island groups |

## Data Sources

| Source | Version | Usage |
|---|---|---|
| GADM | 4.1 | Country and province boundaries |
| Natural Earth | 10m | Alternative country boundaries |

## Verification

Results verified against:
- Türkiye: 39.245472°N, 35.487361°E
- Germany: 51.106364°N, 10.381494°E
- United States: 39.833333°N, -98.583333°W

## References

- Sinnott, R.W. (1984). Virtues of the Haversine. *Sky and Telescope*, 68(2), 159.
- GADM (2023). Database of Global Administrative Areas, v4.1.
- Bourke, P. (1988). Calculating the area and centroid of a polygon.

## Related Projects

- [country-centers.github.io](https://country-centers.github.io)
- [geographic-centroids-dataset](https://github.com/country-centers/geographic-centroids-dataset)
- [middleofcountries.github.io](https://middleofcountries.github.io)

## License

MIT License
