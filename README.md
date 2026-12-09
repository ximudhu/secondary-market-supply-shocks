# Manufacturer Re-releases and Resale Prices of Discontinued Collectibles

Evidence from a Japanese C2C Marketplace

---

## Overview

This project empirically investigates how official manufacturer re-release events erode scarcity premiums in closed consumer-to-consumer secondary markets. When a discontinued collectible is officially re-released, secondary-market prices—which had been sustained by scarcity—are exposed to a credible supply expansion. The central questions are: how large is the price decline, how quickly does it occur, and is there evidence that markets begin adjusting before physical stock becomes available?

The empirical setting is a major closed C2C marketplace for Japanese IP-based collectibles (anime and gaming merchandise). Transaction-level data cover six heterogeneous item types—posable figures, acrylic stands, plush mascots, holographic badges, blind-box badges, and lottery plush toys—spanning re-release events from late 2025 through mid-2026.

## Research Design

The study adopts a dual-anchor event study framework, distinguishing between two event dates for each item: T1 (the public announcement of the re-release) and T2 (the date of physical availability). All price observations are expressed on a relative time axis with T2 as Day 0. This design identifies three event phases: a pre-announcement baseline (Phase 1), an anticipation window between announcement and release (Phase 2), and a post-availability period (Phase 3). By separating T1 from T2, the framework can decompose the total price impact into an anticipation component and a realization component—a decomposition that single-anchor designs cannot achieve.

Prices are normalized to each item's pre-T2 baseline mean, so that a value of 1.0 represents the baseline price level and a value of 0.60 means a price 40% below that baseline.

## Data Pipeline and LLM Validation

A significant methodological challenge in C2C marketplace data is bundle-sale noise: listings that combine multiple units or unrelated items at a single aggregate price, which systematically distort per-unit price estimates. Text-based heuristics are insufficient to identify these listings reliably; visual inspection of product photographs is required.

This project introduces a two-pass multimodal LLM validation pipeline using GPT-4o mini. The pipeline separates purity classification (does this listing match the target SKU?) from quantity counting (how many units are visible?), processing each as an independent API call. This architectural choice resolves a recurring failure mode in single-pass approaches: at temperature=0, presenting a reference image alongside a listing photograph repeatedly led the model to overcount items. Separating the two tasks removed this error in the listings checked by hand. The pipeline also incorporates full-resolution product images (1080x1080px) and structured text context anchors (product name, product type, listing title) to improve classification accuracy.

Of 954 raw transactions, 478 were classified as impure and excluded; after IQR-based outlier treatment and a supplementary pre-event recovery pass, 439 clean transactions remained. Of these, 337 lie inside the event windows, pass a final Phase 3 outlier filter, and enter the analysis.

## Key Findings

Five of six items exhibit below-baseline normalized prices in the post-release period, with average Phase 3 erosion ranging from 6% to 42%.

The case with the largest sample is Item C (plush mascot), whose re-release was announced eight days before the item returned to stores. Prices were approximately 42% below baseline two days after the release date and remained stable at that lower level across 68 subsequent observation days and 207 transactions. Part of the decline had already occurred between the announcement and the release.

For the five items with transactions both before the announcement and between announcement and availability, Phase 2 prices are below Phase 1 levels before any physical stock becomes available, consistent with anticipatory price adjustment after the T1 announcement.

Item F (lottery plush) is the exception by mean: its Phase 3 mean is 9% above baseline, while its Phase 3 median is 8% below. With only five post-release transaction days, this case is inconclusive. Its re-release used a lottery format, and whether that changes the price response cannot be tested with these data.

Selected price trajectory figures are shown below.

![All-item price trajectories](report/figures/fig_01_all_assets_grid.png)

![Cross-item comparison aligned to T2](report/figures/fig_02_combined_overlay.png)

## Repository Structure

```
scripts/
    01_data_ingestion.py        raw CSV consolidation, field extraction, deduplication
    02_cleaning_and_llm.py      two-pass LLM purity classification and unit price recovery
    02b_iqr_recovery.py         supplementary LLM pass to reinstate pre-event IQR-excluded rows
    03_analysis.py              event-phase assignment, daily aggregation, price normalization
    04_visualization.ipynb      figure generation (8 output PNG files)

report/
    Research_Report.md          full working paper (methodology, findings, conclusion)
    figures/                    price trajectory figures for all six items

requirements.txt                Python dependencies
```

## Notes on Data Availability

Raw and cleaned transaction datasets are excluded from this repository. All items are identified by the labels Item A through Item F in the report and figures. The code, folder names, and data files use the identifiers `asset_a` through `asset_f` for the same six items. Item names are withheld.

## Requirements

Python 3.12. See `requirements.txt` for package dependencies. An OpenAI API key is required to run the LLM cleaning scripts (scripts 02 and 02b).
