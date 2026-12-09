# Manufacturer Re-releases and Resale Prices of Discontinued Collectibles: Evidence from a Japanese C2C Marketplace

**Xinlin Hu**
*This version: December 2026. Data collection cutoff: July 31, 2026.*

---

## Abstract

This paper investigates the price dynamics of discontinued, IP-based physical collectibles traded on closed consumer-to-consumer (C2C) secondary markets following a supply shock — namely, an official manufacturer-sanctioned re-release of a previously scarce asset. Using an event study methodology anchored on two distinct event dates — the public announcement date (T1) and the physical availability date (T2) — we construct a relative timeline (T2 = Day 0) and examine transaction price trajectories across an event window extending from 90 days prior to T1 to at most 141 days following T2, for a portfolio of six heterogeneous, illiquid Japanese IP-based alternative assets. Our identification relies on the timing of official re-releases, which is set by manufacturers' production and marketing schedules rather than by short-run movements in secondary-market prices; the decision to re-release a given item may itself reflect accumulated demand, and the current design does not include an untreated comparison group (Section 5.4). We further introduce a novel multimodal LLM-assisted data validation pipeline — employing a two-pass vision-language model architecture — to address the endemic problem of bundle-sale noise in C2C listing environments, a methodological contribution with broader applicability to marketplace transaction data. Across the six-item portfolio, we find that prices fall after T2: five of six items have Phase 3 (post-availability) mean prices below baseline, by 5.7% to 41.6%. The case with the largest sample (Item C, Plush Mascot, announced eight days before availability, 207 Phase 3 transactions) shows a persistent decline to 42% below baseline that is already in place two days after release; prices had already fallen in the days between the announcement and the release. In all five items with transactions both before the announcement and between announcement and availability, prices are lower in the latter period, consistent with an anticipation effect.

**Keywords:** alternative assets, scarcity premium, secondary markets, event study, platform economics, supply shock, C2C marketplaces, illiquid collectibles, IP-based assets

---

## 1. Introduction

The emergence of C2C digital marketplaces — platforms such as Mercari, eBay, and their regional analogues — has institutionalized secondary trading in a class of assets that conventional finance largely overlooks: discontinued, brand-licensed physical collectibles. These objects, produced under intellectual property (IP) licensing agreements, exhibit many of the structural characteristics associated with alternative assets in traditional portfolio theory: low correlation with public equities, inelastic short-run supply, and price formation driven predominantly by perceived scarcity rather than intrinsic utilitarian value.

A central mechanism sustaining elevated secondary-market valuations for such assets is the **scarcity premium** — the price wedge between the asset's original retail price and its prevailing C2C transaction price, attributable to supply-side closure enforced by manufacturers and licensed distributors. So long as the manufacturer refrains from re-releasing a discontinued SKU, the secondary market functions as a closed system in which price discovery is governed exclusively by the interaction of residual supply (held by existing owners willing to sell) and secondary demand (collectors seeking acquisition outside the primary channel).

This equilibrium, however, is vulnerable to a specific class of disruption: the **official re-release event**, in which the original IP rights holder or its manufacturing partner announces and executes a new production run of the previously scarce asset. Such an event constitutes a plausibly **exogenous supply shock** with respect to its timing — it originates outside the secondary market, is determined by strategic considerations at the manufacturer level (e.g., demand from a new licensing window, anniversary campaign, or cross-regional distribution strategy), and injects a credible expectation of expanded supply into a market that had been pricing the asset as scarce. The decision to re-release a particular item is unlikely to be random: manufacturers plausibly favor items with visible secondary-market demand. The design therefore identifies the price response around a sharply dated supply event, not the effect of a randomly assigned re-release.

The informational and price dynamics surrounding such events remain empirically underexplored. While the broader event study literature in finance has documented the speed and completeness of price adjustment to public disclosures in equity markets, analogous investigations in illiquid physical asset markets are scarce. The structural differences are non-trivial: C2C collectible markets feature thin trading, heterogeneous listing quality, asynchronous price discovery, and endemic data quality problems — including the widespread practice of bundling multiple units into a single listing, which systematically distorts observed per-unit prices.

This paper addresses these gaps with three principal contributions:

1. **Empirical evidence on scarcity-premium erosion.** We provide systematic, transaction-level evidence on the magnitude and temporal trajectory of price decline following official re-release announcements and physical availability events across a diversified portfolio of Japanese IP-based alternative assets.

2. **A dual-anchor event study design.** By distinguishing between the announcement date (T1) and the physical availability date (T2), we decompose the shock's total price impact into an *anticipation effect* (the pre-T2 price revision attributable to the credible announcement at T1) and a *realization effect* (the further adjustment upon confirmed availability). This design enables a cleaner attribution of price dynamics that single-anchor studies cannot achieve.

3. **A multimodal LLM validation pipeline for C2C data cleaning.** We introduce a systematic method for detecting and correcting bundle-sale listings using a vision-language model (VLM), substantially improving the signal quality of C2C transaction data — a methodological advance with broad applicability beyond the present study.

The remainder of the paper is organized as follows. Section 2 situates our inquiry within the relevant theoretical literatures on scarcity rents, information disclosure, and platform market dynamics. Section 3 describes the data construction process, the event study design, and our cleaning methodology. Section 4 presents the empirical findings. Section 5 concludes.

---

## 2. Theoretical Framework

### 2.1 Scarcity Rents and Artificial Supply Constraints

Standard resource economics holds that scarcity rents arise whenever binding supply constraints prevent markets from clearing at marginal cost; this framework extends naturally to manufactured goods where scarcity is *strategically* rather than naturally imposed. Manufacturers of luxury goods and limited-edition collectibles routinely exploit artificially constrained supply to sustain price premiums, signal exclusivity, and manage brand equity. This strategy generates a durable secondary-market premium: since primary-channel access is restricted, collectors who missed the initial release window must pay a mark-up to acquire the asset through C2C channels.

In the context of Japanese IP-based alternative assets — a category encompassing licensed character merchandise produced under franchise agreements with anime, manga, and gaming rights holders — this dynamic is particularly pronounced. Production runs are often announced as strictly limited, with no explicit commitment to future restocking. The resulting secondary-market premiums can sustain significant price levels for extended periods, constituting a form of scarcity rent accruing to early acquirers who retain holding positions.

### 2.2 Supply Shocks and Information Disclosure

Standard event study methodology posits that in informationally efficient markets, asset prices adjust rapidly and without bias to the arrival of new public information. A manufacturer's re-release announcement constitutes precisely such an information event: it reveals that the supply constraint is, in fact, temporary and reversible. Under the efficient markets hypothesis, secondary-market prices should adjust immediately at T1 to reflect the updated expectation of future supply.

However, several frictions specific to C2C collectible markets may cause adjustment to be slower, incomplete, or non-monotonic:

- **Illiquidity and thin trading:** Low transaction frequency impedes rapid price discovery, as sellers may not update asking prices continuously.
- **Belief heterogeneity:** Agents may disagree about the credibility of a re-release announcement, the likely volume of new supply, or the timing of physical availability, resulting in gradual rather than instantaneous price convergence.
- **Anchoring and loss aversion:** Sellers who acquired assets at elevated secondary-market prices may be reluctant to mark down holdings to reflect new supply expectations, consistent with anchoring and loss-aversion effects well-documented in illiquid asset markets.
- **Delivery uncertainty:** Between T1 and T2, uncertainty about whether the re-release will actually ship on schedule may suppress the full price adjustment until physical availability is confirmed.

These frictions motivate our dual-anchor design: by examining price dynamics both at T1 and T2, we can empirically characterize the *speed* and *completeness* of adjustment — questions that bear directly on the degree of informational efficiency in this asset class.

### 2.3 Platform Economics and C2C Market Structure

According to two-sided platform economics theory, C2C marketplaces such as Mercari function as intermediaries mediating transactions between atomistic buyers and sellers. In contrast to dealer markets or auction houses, C2C platforms exert minimal direct influence over price formation: listing prices are set unilaterally by sellers, and transaction prices emerge from bilateral negotiation or direct purchase at listed prices. This structure implies that price dynamics reflect the *aggregate* of individual seller beliefs and strategies, rather than a centralized market-making process.

The closed nature of such platforms — in the sense that supply of the underlying asset is not endogenously responsive to secondary-market price signals — creates conditions for sustained scarcity premiums. A re-release event breaks this closure by re-coupling the secondary market to the primary supply chain, fundamentally altering the market's informational environment and supply expectations.

---

## 3. Data & Methodology

### 3.1 Data Sources and Portfolio Construction

Transaction-level price data were sourced from aucfan.com, a third-party price history aggregation service that tracks completed transactions across major Japanese C2C marketplaces, including Mercari Japan. The service provides access to historical listing-level records — including transaction price, transaction date, listing title, thumbnail image URL, and item page URL — which were exported as timestamped CSV files and stored per item in a hierarchical directory structure (`data_raw/{asset_id}/`). The data coverage reflects aucfan's full transaction history for each queried search term, subject to the platform's retention window; the data collection process for this study was concluded on **July 31, 2026**, which constitutes the right-censoring boundary for all post-T2 observation windows.

To maximize the generalizability of our findings across item types — and to guard against conclusions that are idiosyncratic to a single product category — we constructed a **portfolio** comprising six illiquid physical items in four product formats (figure, acrylic stand, plush toy, and pin badge), listed in Table 1:

**Table 1: Items, Re-release Formats, and Event Dates**

*Panel A: Re-release format*

| Item | Type | Re-release format | Buyer can choose this item | Re-release price |
|---|---|---|---|---|
| Item A | Posable Figure | Pre-order through the official store | Yes | ¥6,800 |
| Item B | Acrylic Stand | Pre-order | Yes | ¥1,595 |
| Item C | Plush Mascot | Stock sale (restock at official stores) | Yes | ¥1,540 |
| Item D | Holographic Badge | Made to order | Yes | ¥440 |
| Item E | Blind-Box Badge | Stock sale in two batches (March 5 and March 18), marked limited quantity; blind box | No (six designs, equal odds) | ¥550 per box |
| Item F | Lottery Plush | Online prize lottery | No (about 6% per draw) | ¥1,320 per draw |

*Formats and prices are taken from official sales pages and announcements where these are still online. The sales pages for Items B and D are no longer online: Item B's are taken from a merchandise news page, and Item D's are those recorded when the item was selected. Quantities sold are not public.*

*Panel B: Event dates and observation windows*

| Item | T1 (Announcement) | T2 (Availability) | T1→T2 Lead | Phase 3 Obs. Window |
|---|---|---|---|---|
| Item A | 2025-08-26 | 2025-12-26 | 122 days | +120d (complete) |
| Item B | 2026-04-03 | 2026-06-11 | 69 days | +50d (right-censored) |
| Item C | 2025-12-11 | 2025-12-19 | 8 days | +120d (complete) |
| Item D | 2025-10-16 | 2026-01-22 | 98 days | +120d (complete) |
| Item E | 2026-03-02 | 2026-03-12 | 10 days | +141d (complete) |
| Item F | 2025-07-31 | 2026-05-21 | 294 days | +71d (right-censored) |

*Right-censored windows end at the data collection cutoff (July 31, 2026); see Section 3.5.*


We selected items whose previous release had arrived about six months or more before the announcement of the re-release studied here. The six items span a meaningful range of product formats, price tiers, and collector-market dynamics, from highly engineered posable figures (Item A) to accessory-grade holographic badges (Item D) and chance-based lottery plush toys (Item F). This cross-category diversity strengthens the external validity of any price-dynamic patterns identified.

In accordance with data privacy norms and to maintain analytical focus on structural market phenomena rather than IP-specific narratives, all items are referred to by the labels Item A through Item F throughout this paper. Item names are kept only in internal data files and are withheld from published outputs.

### 3.2 Dual-Anchor Event Study Design

We adopt a **dual-anchor event study** framework, identifying two event dates for each item:

- **T1 (Announcement Date):** The date on which the manufacturer or official distributor publicly disclosed the re-release, typically via official social media channels or licensed retailer announcements. T1 marks the onset of *informational exposure* to the supply shock.
- **T2 (Physical Availability Date):** The date on which re-released units became physically accessible to consumers through primary retail channels (in-store availability or fulfillment of pre-orders). T2 marks the onset of *material supply expansion*.

All price observations are expressed on a **relative time axis** $\tau = \text{calendar date} - T2$, with T2 defined as Day 0. This alignment removes calendar-date heterogeneity across items and enables superimposable cross-item comparison of price trajectories. Under this parameterization, T1 corresponds to a negative relative day $\tau_{T1} = T1 - T2 < 0$ for all six items.

The **primary event window** spans from 90 days prior to T1 through the item-specific post-availability cutoff (a target of +120 days after T2; the three exceptions are described in Section 3.5.2): $`\tau \in [\tau_{T1} - 90,\ \tau_{\max}]`$, where $`\tau_{T1} = T1 - T2`$ (a negative integer) and $`\tau_{\max}`$ is the item-specific post-availability cutoff (`max_post_day` in the code), which reflects each item's data availability (see Table 1). The 90-day pre-T1 window is defined as Phase 1 (pre-announcement baseline); the T1-to-T2 interval constitutes Phase 2 (anticipation period); and $\tau \geq 0$ defines Phase 3 (post-availability). All pre-T2 observations ($\tau < 0$, combining Phase 1 and Phase 2 where applicable) serve as the baseline estimation pool; full details of the baseline construction are provided in Section 3.6.

### 3.3 Data Cleaning and Outlier Treatment

The raw transaction dataset comprised **954 observations** across the six items following global deduplication. Data cleaning proceeded through three sequential stages.

**Stage 1 — LLM purity classification** (described in detail in Section 3.4) was applied uniformly to all transactions. Listings classified as impure — bundles combining the target SKU with unrelated items, or items that did not match the reference product's SKU identity — were excluded from the analytical sample. Listings containing several units of the target SKU alone were retained, and their prices were divided by the unit count (Section 3.4). A keyword-based title pre-filter was applied prior to any API call; the filter flags listings containing explicit bundle indicators such as 詰め合わせ (assorted lot), 福袋 (lucky bag), and アソート (assortment). In the final production run, zero rows were hard-filtered at this stage because none of the exported listing titles contained these terms; all bundle detection was therefore performed by the visual classifier. Of the 954 raw transactions, **478 (50.1%)** were classified as impure and removed, yielding 476 LLM-pure rows. The elevated impure rate is expected: figure lots and plush-toy bundles are routinely bundled with other IP merchandise on Mercari, and the classifier is designed to be conservative (favoring exclusion over inclusion) to preserve price series integrity.

**Stage 2 — IQR-based outlier treatment and recovery** began with a per-item Tukey fence (1.5 × IQR) applied to the per-unit prices of all LLM-pure rows, with all event phases pooled. This fence removed 48 observations (10.1% of LLM-pure rows), leaving 428 rows. For items with many low-priced post-release transactions, the pooled fence also removed genuine high-price pre-T2 transactions, which would artificially compress the very baseline against which supply shock effects are measured. A supplementary recovery pass therefore re-examined 58 candidate rows, defined as listings absent from the clean set (whether excluded by the classifier or by the fence) whose raw price exceeded the item's upper fence and whose transaction date was before T2 and no more than 90 days before T1. These rows were classified again by the LLM without any IQR constraint; 11 were classified as pure and reinstated (two for Item A, eight for Item C, and one eight-unit lot for Item D), giving **439 transactions** in the clean dataset.

**Stage 3 — Event-window restriction and Phase 3 fence** takes place in the analysis itself. Only transactions inside each item's event window (Section 3.2) enter the analysis, which leaves 348 of the 439 clean transactions. Within the window, a second per-item Tukey fence (1.5 × IQR) was applied to Phase 3 transactions only ($\tau \geq 0$), for items with at least four Phase 3 transactions. Pre-T2 transactions were intentionally left unfiltered at this stage, because pre-release prices are structurally higher than post-release prices. This fence removed 11 further observations, so **337 transactions** enter the analysis in Section 4. Nine of the 11 are for Item C. Eight of these were priced at ¥5,555 or ¥5,650, just above the upper fence of ¥5,554, and one at ¥3,750, below the lower fence of ¥3,778. The other two are for Item E, at ¥888 and ¥800, below its lower fence of ¥1,059. Removing them barely changes Item C's Phase 3 mean (0.584 either way) but raises Item E's from 0.874 to 0.943, so Item E's result is sensitive to this step (Section 4.4).

### 3.4 Multimodal LLM Validation Pipeline

A pervasive and systematically underaddressed problem in C2C marketplace data is the **bundle-sale listing**: a single listing that packages multiple units of the target item — or combines the target item with unrelated items — at a single aggregate price. If ingested without correction, bundle listings introduce upward-biased per-unit price observations that contaminate the estimated price trajectory, particularly in the post-shock period when sellers frequently liquidate accumulated inventory in bulk. Text-only heuristics are insufficient for reliable identification, since listing titles routinely omit quantity information or use ambiguous phrasing; reliable disambiguation requires visual inspection of the product photograph.

We address this through a dedicated **multimodal LLM validation pipeline** with the following design components.

#### 3.4.1 Image Resolution Upgrade

Early-stage data collection retrieved the default CDN thumbnail associated with each listing (approximately 240 px compressed). For the production pipeline, we resolved all thumbnails to original full-resolution product photographs (1080 × 1080 px) via a deterministic URL transformation applied to Mercari's content delivery network. Full-resolution images provide materially greater discriminative information for both SKU identity assessment and quantity counting — particularly for small-format items such as pin badges, where multi-unit arrangements would be imperceptible in thumbnails.

#### 3.4.2 Text Context Anchor System

Each API call incorporates three structured text fields extracted from item configuration and listing data:

- **Reference product name** (`jp_name`): the official Japanese product name of the target SKU, used to anchor the model's identity judgment to the specific character, franchise, and series.
- **Reference product type** (`product_type`): the product category (e.g., *ぬいぐるみ・マスコット* for plush mascots, *缶バッジ* for pin badges), providing a categorical anchor that helps discriminate between visually similar items of different product types sold under the same IP.
- **Listing title** (`title`): the seller's own title text, which may contain supplementary condition descriptors, character names, or lot-size signals not discernible from the photograph.

In cases of conflict between textual and visual signals — for instance, listing titles with inflated keyword lists (*keyword stuffing*) that enumerate multiple product types — the pipeline specifies that visual evidence takes precedence as the higher-fidelity channel. This prevents false-impure classifications driven by title-level noise.

#### 3.4.3 Model Selection

The VLM used in production is **GPT-4o mini**, accessed via the OpenAI API at temperature = 0, which makes outputs more repeatable but, according to OpenAI's documentation, does not guarantee identical outputs across calls. An earlier iteration employed a lighter model (GPT-4.1 nano); the upgrade to GPT-4o mini was motivated by substantially improved SKU discrimination for cases involving visually similar items within the same franchise — for example, different character variants within a badge series that differ in colorway and facial design but share the same format and packaging.

#### 3.4.4 Two-Pass Architecture

The most significant architectural innovation in the pipeline is its decomposition into two independent API calls per qualifying transaction. This design was motivated by a recurring failure mode in single-call implementations that prompt revisions did not fix.

**Design motivation.** In our tests at temperature = 0, GPT-4o mini repeatedly made the same counting error: when two photographs depicting the same product category in comparable packaging (for example, a reference image of a plush mascot in a transparent bag alongside a listing photograph of the same type of plush mascot in a similar bag) were submitted in a single multi-image prompt, the model returned `quantity = 2` for a listing that showed one unit. Five rounds of prompt revision, covering explicit counter-instructions, chain-of-thought quantity-reasoning scaffolding, asymmetric image labeling, and role-differentiated image descriptions, did not correct the error.

**Architecture.** The two-pass solution decouples the classification tasks that caused the visual confusion:

- **Call 1 — Purity Classification** (`_call_vision_api`): Receives both the reference image (Image A, the official product photograph) and the listing photograph (Image B), together with the three text context fields. The model returns a structured JSON response `{"is_pure": bool, "reason": str}` classifying whether the listing represents a single-SKU, target-matching item. Listings with `is_pure = False` are excluded from the sample; no further API call is made.

- **Call 2 — Quantity Counting** (`_count_items_api`): Triggered *only* when Call 1 returns `is_pure = True`. Receives *only* Image B — the listing photograph — without any reference image. The model returns `{"quantity": int}` representing the number of complete, independently saleable units visible in the photograph. Without the reference image, the over-counting error did not recur in the listings we checked.

Per-unit prices are then recovered as:

```math
P_{\text{unit}} = \frac{P_{\text{raw}}}{q_{\text{LLM}}}
```

where $`P_{\text{raw}}`$ is the listing's transaction price (`price_raw`), $`q_{\text{LLM}}`$ is the unit count returned by Call 2 (`llm_quantity`), and $`P_{\text{unit}}`$ is the resulting per-unit price (`true_unit_price`).

This decomposition ensures that purity judgment benefits from comparative visual context (both images) while quantity counting is free from cross-image reference confusion (one image only). The two-pass architecture was checked by hand on two random samples of 12 listings (two per item, drawn with seed = 42 and seed = 7). In each sample one listing returned an API error, leaving 11. All 11 were classified correctly at seed = 42, including the four listings that the single-call version had miscounted as two units. At seed = 7, 10 of 11 were correct, with one false negative and no false positives.

#### 3.4.5 Known Limitations: False Negatives

The pipeline is prone to **false negative** errors — genuine single-unit, target-matching listings incorrectly classified as impure — arising from legitimate inter-seller variation in photography style. Differences in background color, lighting angle, or packaging presentation (for example, a product photographed against a gray fabric backdrop rather than the plain white background used in the reference image) can cause the model to infer a "different design" and return `is_pure = False`. In the seed = 7 sample, one Item C listing exhibited this pattern. It is one of four Item C listings checked across the two samples, which is too few to estimate a false negative rate. No false negatives were observed among the listings checked for the remaining five items. Crucially, false negatives reduce the analytical sample size but do not add wrong prices to the series. Whether the excluded listings differ in price from the retained ones was not tested. Item C still has the largest clean sample in the portfolio (251 observations).

### 3.5 Data Nuances and Sample Limitations

#### 3.5.1 Short Lead Time: The Case of Item C

Item C has the shortest lead time in the portfolio. Its return to stores on December 19, 2025 (T2) was announced on the official store's social media account on December 11 (T1), eight days earlier.

With only eight days between T1 and T2, Phase 2 contains three transaction days (τ = −5 to −3, normalized prices 0.75–0.84, one to two transactions per day). Their mean of 0.795 is 29.3% below the mean of the five Phase 1 transaction days (1.123). Because these Phase 2 days enter the baseline pool, they lower the baseline mean, so Item C's Phase 3 decline is smaller when measured against the pooled baseline (−41.6%) than against the Phase 1 mean alone (−48.0%). The thin trading on these days limits what can be said about how quickly prices responded to the announcement.

#### 3.5.2 Right-Censored Observations: Data Collection Cutoff of July 31, 2026

The data collection process for this study was terminated on **July 31, 2026**, imposing a hard right-censoring boundary on all post-T2 observation windows. For items with late T2 dates, this constraint materially truncates the observable post-event window:

- **Item B** (T2: 2026-06-11): post-event window truncated at +50 days (~42% of the target +120-day window).
- **Item E** (T2: 2026-03-12): observable window extends to +141 days, fully covering the target +120-day window; effectively complete despite the cutoff. Unlike the other complete items, Item E's window was extended beyond +120 days because trading was sparse and five retained transaction days fall between τ = +121 and τ = +137. Capping the window at +120 changes the Phase 3 mean from 0.943 to 0.954 (−5.7% to −4.6%) and does not alter the qualitative result.
- **Item F** (T2: 2026-05-21): post-event window truncated at +71 days (~59% of the target +120-day window).

For right-censored items, we do not extrapolate beyond the observed data. Instead, we confine inferences to the truncated observation period and note explicitly where the absence of full-window data limits comparability with uncensored items. Importantly, the early post-shock period — during which the most dramatic price dislocations are theoretically expected — is fully observed for all items, preserving the core evidentiary value of the truncated samples in capturing the *initial dynamics* of scarcity-premium erosion.

#### 3.5.3 Phase 1 Baseline Sparseness and Anticipation-Period Contamination

A structural limitation of the dataset is the scarcity of Phase 1 (pre-announcement, $`\tau \in [\tau_{T1} - 90, \tau_{T1})`$) transactions for most items. The IQR-based cleaning step — necessary to remove post-release low-price anomalies — has the side effect of excluding some genuine high-price pre-event transactions when the combined-phase price distribution is used to calculate the fence. After recovery via the supplementary recovery pass (Section 3.3), usable Phase 1 transaction days per item remain sparse: Item A (1 day), Item B (8 days), Item C (5 days), Item D (7 days), Item E (5 days), Item F (0 days, as all observable pre-T2 data falls within the T1→T2 Phase 2 window given $\tau_{T1} = -294$).

Because Phase 1 data alone is too sparse to construct a pure-scarcity baseline for some items (Item A has one Phase 1 transaction day and Item F has none), the baseline mean $\bar{P}_{i}^{\text{pre}}$ is computed for all six items across *all* pre-T2 transaction days ($\tau < 0$), pooling Phase 1 and Phase 2 observations. This means the baseline incorporates the anticipatory price adjustment that occurs during Phase 2 — after the T1 announcement has already signaled the forthcoming supply expansion. The practical consequence is that measured Phase 3 normalized declines are benchmarked against an already partially adjusted baseline, and therefore *understate* the total supply shock impact relative to the pure pre-announcement scarcity level.

#### 3.5.4 Item D: Several Designs per Character and Multi-Unit Lots

Item D (Holographic Badge) is one design of one character in a made-to-order badge series in which the same character appears in several designs that share the same format and packaging. In the two hand-checked samples (Section 3.4), all four Item D listings were classified correctly, including one listing of a different design of the same character, which the classifier excluded. Four listings are too few to rule out that a few listings of other designs remain in Item D's price series. In addition, most of Item D's observations are multi-unit lots. Of the 46 transactions in the event window, 35 contain more than one badge (up to 30), and their unit prices are the lot price divided by the unit count returned by the classifier (Section 3.4).

### 3.6 Price Normalization: Indexation to Baseline Mean

To facilitate cross-item comparison despite heterogeneous absolute price levels — which differ by a factor of about 20 across the portfolio — we employ **indexation to the pre-event baseline mean**. For each item $i$, daily median transaction prices are expressed as a ratio relative to the item's baseline mean price:

$$\tilde{P}_{i,\tau} = \frac{P_{i,\tau}}{\bar{P}_{i}^{\text{pre}}}$$

where $P_{i,\tau}$ denotes the daily median transaction price of item $i$ at relative day $\tau$, and $\bar{P}_{i}^{\text{pre}}$ denotes the mean of daily median prices across all pre-T2 transaction days for item $i$. Formally:

$$\bar{P}_{i}^{\text{pre}} = \frac{1}{|D_i^{\text{pre}}|} \sum_{\tau \in D_i^{\text{pre}}} P_{i,\tau}$$

where $D_i^{\text{pre}} = \lbrace \tau < 0 : \tau \text{ has at least one clean transaction for item } i \rbrace$ is the set of pre-T2 transaction days. This **equal-day-weighting** scheme gives each calendar day a single vote in the baseline calculation, regardless of the number of individual transactions on that day. The alternative — computing the mean directly over individual transactions — would allow a single high-frequency trading day with many transactions to disproportionately anchor the baseline, which is particularly undesirable given the heterogeneous transaction density across the pre-event period.

Under this indexation, the normalized price equals **1.0** throughout the baseline period by construction (specifically, the mean of the daily medians over $D_i^{\text{pre}}$ is identically 1.0 only by averaging; individual pre-T2 days may fall above or below 1.0 depending on within-period price variation). Post-event values carry a direct economic interpretation: a value of $\tilde{P}_{i,\tau} = 0.60$ indicates that the item's transaction price has declined to 60% of its pre-shock baseline, that is, to **40% below baseline**. Throughout the paper, "erosion" refers to this percentage decline in price relative to baseline. Values above 1.0 would indicate transient price appreciation relative to the baseline reference.

This formulation is preferred over min-max scaling for the present application because it (i) preserves a stable, economically meaningful reference point regardless of intra-period price volatility, and (ii) avoids the boundary distortion and negative-value artifacts that arise under range-based normalization when post-event prices fall below the pre-event minimum — a common occurrence in supply-shock contexts.

**Important caveat on baseline composition.** For all six items, the pre-T2 baseline pool includes Phase 2 (post-announcement, pre-availability) observations in addition to Phase 1 (pre-announcement) observations (Section 3.5.3); for Item F it consists of Phase 2 observations only. The baseline mean therefore already reflects some degree of anticipatory price adjustment induced by the T1 announcement. Measured Phase 3 normalized values should be interpreted as decline *relative to the announcement-period average baseline*, rather than relative to a pure pre-announcement scarcity level.

---

## 4. Findings

The empirical analysis reveals a consistent and economically significant pattern of scarcity-premium erosion following official re-release events across the six-item portfolio. Five of the six items exhibit below-baseline normalized prices during Phase 3 (the post-availability period), with Phase 3 mean erosion ranging from 5.7% to 41.6% and trailing 30-day erosion reaching as high as 47.1%. The single exception by mean, Item F (Lottery Plush), has only five Phase 3 transaction days and a Phase 3 median below baseline, so its result is inconclusive (Section 4.6). The size of the decline varies widely across items and is not ordered by announcement lead time; the items also differ in how each re-release was sold (Section 4.7).

**Table 2: Per-Item Summary of Normalized Price Dynamics**

| Item | Type | Baseline Mean | Pre-T2 Obs. | Phase 3 Mean | Change | Phase 3 Median | Last 30d Mean | Phase 3 Days |
|---|---|---|---|---|---|---|---|---|
| Item A | Posable Figure | ¥7,365 | 5 txns / 5 days | 0.705 | **−29.5%** | 0.720 | 0.529 § | 7 |
| Item B | Acrylic Stand | ¥2,074 | 12 txns / 11 days | 0.674 | **−32.6%** | 0.674 | 0.674 † | 1 † |
| Item C | Plush Mascot | ¥7,886 | 10 txns / 8 days | 0.584 | **−41.6%** | 0.579 | 0.563 | 68 |
| Item D | Holographic Badge | ¥498 | 25 txns / 21 days | 0.867 | **−13.3%** | 0.831 | 0.867 ‡ | 17 |
| Item E | Blind-Box Badge | ¥2,644 | 6 txns / 6 days | 0.943 | **−5.7%** | 0.916 | 0.835 | 16 |
| Item F | Lottery Plush | ¥9,800 | 19 txns / 15 days | 1.091 | **+9.1%** | 0.918 | 1.091 † | 5 |

*† Phase 3 contains only 1 (Item B) or 5 (Item F) transaction days; column values based on all available Phase 3 data. Item B right-censored at τ = +50 days. Item F right-censored at τ = +71 days.*
*‡ Item D's last-30-day mean (5 transaction days, τ = +101 to +118) coincides with its Phase 3 mean after rounding.*
*§ Item A's trailing 30-day interval contains only 1 observation day (τ = +113); this figure is the value of that single transaction, not a multi-day average.*

**Table 3: Phase Decomposition — Anticipation and Realization Effects**

| Item | Phase 1 Mean | Phase 2 Mean | Anticipation Effect (P2 vs P1) | Phase 3 Mean | Realization Effect (P3 vs P2) |
|---|---|---|---|---|---|
| Item A | 1.140 (1 day) | 0.965 (4 days) | −15.4% | 0.705 | −26.9% |
| Item B | 1.101 (8 days) | 0.732 (3 days) | **−33.5%** | 0.674 | −7.8% |
| Item C | 1.123 (5 days) | 0.795 (3 days) | −29.3% | 0.584 | −26.5% |
| Item D | 1.047 (7 days) | 0.976 (14 days) | −6.8% | 0.867 | −11.2% |
| Item E | 1.057 (5 days) | 0.714 (1 day) | −32.5% * | 0.943 | +32.1% * |
| Item F | — (0 days) | 1.000 (15 days) | — | 1.091 | +9.1% |

*\* Item E's Phase 2 consists of a single transaction day; both comparisons involving Phase 2 are indicative only.*

---

**Figure 1: All-Item Price Trajectories (Normalized by Pre-T2 Baseline Mean)**

![Figure 1 — Secondary Market Price Trajectories across all six items](figures/fig_01_all_assets_grid.png)

*x-axis: τ (days relative to T2 = Day 0); y-axis: normalized price (baseline = 1.0). Filled circles = reliable days (n ≥ 3 transactions); hollow circles = sparse days (n < 3). Solid line = 7-point rolling median. Vertical dashed-dot line = T1 (announcement); vertical solid line = T2 (release). Phase shading: blue = Phase 1, orange = Phase 2, green = Phase 3. [!] marks right-censored observation windows.*

---

### 4.1 Item C: The Largest Sample and a Two-Step Decline

Item C (Plush Mascot) provides the largest sample in the portfolio. Its Phase 3 observation window spans **68 transaction days** and encompasses **207 individual transactions**, about 80% of all Phase 3 transactions across the six items (207 of 260) (Figure 1, Panel C; Appendix Figure A-C).

Prices fall in two steps. In the five Phase 1 transaction days before the announcement, normalized daily medians average 1.123. In the three Phase 2 transaction days between the announcement and the release (τ = −5 to −3), they are between 0.75 and 0.84, about 29% below the Phase 1 mean (Section 3.5.1). In the first two retained post-T2 transaction days (τ = +2 and τ = +3, corresponding to December 21 and December 22, 2025), the normalized daily median is approximately 0.564–0.569, roughly 43% below the pooled baseline and about 50% below the Phase 1 mean. The single τ = +1 transaction (¥5,555) lies just above the Phase 3 fence and is excluded (Section 3.3).

What is equally notable is the subsequent *stability* of the new lower equilibrium. Over the 68 Phase 3 transaction days, the rolling median normalized price remains confined to a narrow range of approximately 0.55–0.65, with a Phase 3 mean of **0.584 (−41.6%)** and a trailing 30-day mean of **0.563 (−43.7%)**. The Phase 3 normalized series exhibits low variance, with no discernible further decline: the market appears to have correctly priced the supply expansion at T2 and settled rapidly at a new scarcity-premium level consistent with the expanded (but still finite) supply of re-released units. This pattern of *immediate, large-magnitude, and stable* adjustment is consistent with the hypothesis of a well-functioning secondary market that efficiently incorporates the physical supply shock upon realization.

### 4.2 Item A: Prices Below Baseline Throughout Phase 3 (Posable Figure)

Item A (Posable Figure) trades below baseline throughout Phase 3, though sparse pre-event data (5 transactions across 5 days: 1 in Phase 1 and 4 in Phase 2) limits the precision of the baseline estimate (Figure 1, Panel A; Appendix Figure A-A). The T1→T2 lead time of 122 days provides an extended Phase 2 anticipation window; the mean normalized Phase 2 price (0.965) is already 15.4% below the single Phase 1 data point (1.140), suggesting that some anticipatory re-pricing occurred following the T1 announcement.

Phase 3 records 7 transaction days between τ = +29 and τ = +113, with all days having $n = 1$ transaction (reflecting thin trading). All seven observations are below baseline, between 0.53 and 0.81, but they move up and down within this range and do not show a steady decline. The Phase 3 mean normalized price is **0.705 (−29.5%)**; the final recorded observation (τ = +113) stands at **0.529 (−47.1%)**, the lowest point in the observation window. Given only one observation falls in the terminal 30-day interval (τ = +113 alone), this terminal value should be read as an *indicative endpoint* rather than a robust 30-day average: it is consistent with prices staying well below baseline, but the thin data prevent a precise estimate of the steady-state Phase 3 price.

### 4.3 Item D: Muted Shock for a Multi-Version Holographic Badge

Item D (Holographic Badge) exhibits the second-smallest Phase 3 erosion among the five items below baseline (after Item E), with a Phase 3 mean of **0.867 (−13.3%)** (Figure 1, Panel D; Appendix Figure A-D). Its 98-day T1→T2 lead time provided a substantive Phase 2 observation window (14 transaction days); Phase 2 prices fluctuate with only modest mean decline from Phase 1 (Phase 2 average 0.976 vs Phase 1 average 1.047, a −6.8% anticipation effect). The anticipation component is the weakest among the four items with both Phase 1 and Phase 2 data, while the realization component (−11.2%) falls between Item B's (−7.8%) and Item A's (−26.9%).

The muted response may partly reflect the product format itself: at a baseline mean of ¥498 per unit, Item D occupies the lowest absolute price tier in the portfolio and may attract a consumer segment with lower sunk-cost sensitivity to the re-release event. Additionally, as noted in Section 3.5.4, Item D is one of several designs of the same character, and a few listings of other designs may remain in its price series.

A notable feature in the Phase 1 data is the τ = −100 observation point: a batch purchase of 8 units at an aggregate price of ¥7,000, yielding a per-unit price of ¥875 after the pipeline's quantity extraction and normalization. This lot purchase was recovered by the supplementary recovery pass (Section 3.3) and is visible in the visualization as an annotated outlier well above the Phase 1 normalized range (~1.76×). Multi-unit lots are common for this item (Section 3.5.4), so the lot size is not unusual. What stands out is the unit price, the highest in the event window.

### 4.4 Item E: Smallest Shock with Delayed Deepening (Blind-Box Badge)

Item E (Blind-Box Badge) records the smallest Phase 3 erosion in the portfolio by mean, at **0.943 (−5.7%)**. This figure depends on the Phase 3 fence (Section 3.3), which removes two low-priced Item E transactions (¥888 at τ = +43 and ¥800 at τ = +140). Without the fence, the Phase 3 mean is 0.874 (−12.6%) and the median is 0.908 (−9.2%). The Phase 3 trajectory is, however, considerably noisier than for other items: daily prices oscillate substantially above and below baseline for the first 90 days of Phase 3 (τ = +7 to +84, ranging from 0.68 to 1.32), reflecting the high variability inherent in single-transaction-per-day observations. A more pronounced downward drift is visible in the terminal portion of the window: the 6 observation days between τ = +119 and τ = +137 yield a mean normalized price of **0.835 (−16.5%)**, suggesting that secondary-market prices were under more sustained downward pressure in the later post-release period. With a lead time of 10 days, Phase 2 contains a single transaction (normalized price 0.714), which is too little to describe any pre-release adjustment. Overall, Item E's evidence is directionally consistent with the supply-shock hypothesis but should be interpreted with caution given the high per-day variance and the potential influence of individual outlier transactions on aggregate statistics.

### 4.5 Item B: Strong Anticipation Effect, Truncated Phase 3 (Acrylic Stand)

Item B (Acrylic Stand) is right-censored at τ = +50 days due to the data collection cutoff, and in practice contains only a **single Phase 3 transaction day** (τ = +34, $n = 1$), making Phase 3 trajectory inference infeasible. The single Phase 3 observation (normalized price 0.674) is directionally consistent with continued post-release erosion, but insufficient to characterize its dynamics.

Item B's principal evidential contribution lies in its **Phase 2 anticipation effect**, which is among the strongest in the portfolio: the Phase 2 mean normalized price (0.732, across 3 transaction days) represents a −33.5% decline from the Phase 1 mean (1.101, across 8 days). This marked pre-release adjustment indicates that the T1 announcement (69 days before T2) generated rapid downward revision of secondary-market expectations — a larger anticipatory correction than observed for any other item with quantifiable Phase 1 and Phase 2 data. Whether this reflects the specific nature of the acrylic stand format (lower collector inertia), the credibility of this particular re-release announcement, or idiosyncratic demand characteristics cannot be determined from the present data, but the pattern is consistent with the efficient anticipation hypothesis.

### 4.6 Item F: No Clear Phase 3 Decline (Lottery Plush)

Item F (Lottery Plush) is the only item whose Phase 3 normalized mean is above baseline, at **1.091 (+9.1%)**. Its Phase 3 median, however, is **0.918 (−8.2%)**. Three of the five Phase 3 transaction days are below baseline (0.77 to 0.92), and the mean is pulled up by the last two (τ = +13 and τ = +24, at 1.39 and 1.47). The data therefore show no clear Phase 3 decline for Item F, and no clear increase either.

**The lottery format.** Item F was sold through an online *kuji* (prize lottery). Buyers pay ¥1,320 per draw and receive one prize at random. The plush is the top prize tier, which makes up 35% of draws, and it comes in six characters with equal odds, so a single draw yields Item F with a probability of about 6%. The re-release was a re-run of the same lottery. Unlike the re-releases of Items A to D, it did not sell this item at a fixed retail price, so no retail price sets a ceiling on its resale price. The number of draws sold is not public. The absence of a clear Phase 3 price decline is consistent with this, but five Phase 3 transaction days are too few to test it.

**Baseline composition.** Item F has a T1→T2 lead time of 294 days, the longest in the portfolio, and all observable pre-T2 data falls within Phase 2 (the earliest available transaction is at τ = −287). Pre-T2 prices fall into two periods. On the six transaction days between τ = −287 and τ = −64, prices are between ¥11,999 and ¥15,555, except for one transaction at ¥2,222 (τ = −113). On the nine transaction days between τ = −20 and τ = −3, daily medians are between ¥7,777 and ¥8,888. No transactions are observed between τ = −64 and τ = −20, so the data show that prices were lower in the three weeks before T2 than earlier in Phase 2, but not when the decline happened or how gradual it was. The baseline mean of ¥9,800 averages over both periods and does not represent the peak scarcity premium. In Phase 3, the three transactions at τ = +13 and τ = +24 (¥12,999 to ¥14,444) are back at the earlier price level. The ¥2,222 transaction was checked against its listing photograph and is the same product, sold at an unusually low price, so it is kept in the data; excluding it would raise the baseline mean to ¥10,341 and change the Phase 3 mean to 1.034 (+3.4%) and the Phase 3 median to 0.870 (−13.0%).

**Sample constraints.** With only 5 Phase 3 transaction days and 6 total Phase 3 transactions, Item F's Phase 3 normalized mean carries high estimation uncertainty. No substantive statistical inference can be grounded in a five-observation sample, and the directional result may not survive replication with a more complete post-release observation window.

### 4.7 Cross-Sectional Patterns and Interpretation

Two overarching patterns emerge from comparing Phase 3 outcomes across the portfolio.

**Announcement lead time and the anticipation-versus-realization decomposition.** Lead times range from 8 days (Item C) to 294 days (Item F). For the five items with both Phase 1 and Phase 2 data (A, B, C, D, and E), Phase 2 mean normalized prices fall below their respective Phase 1 means (Table 3), which is consistent with secondary-market participants pricing in the forthcoming supply expansion before physical availability. Lead time does not order the Phase 3 declines: the two shortest leads (Item C, 8 days; Item E, 10 days) have the largest and the smallest declines among the five items that fell (−41.6% and −5.7%). This anticipation-and-realization structure is qualitatively consistent with the efficient markets hypothesis: the announcement triggers an initial price revision, and the remaining gap is closed upon physical realization at T2.

The relationship between announcement lead time and anticipation magnitude is not monotone: Item B (69-day lead) exhibits the sharpest Phase 2 decline (−33.5%), Items E (10-day lead) and C (8-day lead) follow at −32.5% and −29.3%, and Item D (98-day lead) shows the smallest (−6.8%), suggesting that product-type demand elasticity and announcement credibility — not lead time alone — moderate the speed of anticipatory adjustment. The cross-item comparison is further complicated by the baselines: every item's Phase 3 normalized value is benchmarked against a baseline that already reflects partial anticipatory adjustment, to a degree that differs across items, so the Phase 3 values capture only the post-T2 component and understate the total decline from pre-announcement prices.

**Re-release format.** The contrast between Item F (lottery mechanism, Phase 3 mean +9.1%) and the other five items (−5.7% to −41.6%) suggests that the re-release format may matter for shock magnitude, although Item F's own result is inconclusive (Section 4.6). The re-releases differ in format: for Items A to D buyers could buy the specific item at a fixed retail price, whereas Items E and F were sold through random draws (Table 1). If the format matters, how a re-release is sold, and not only its announcement, would affect how far prices fall. The present data cannot test this, because only two of the six re-releases used random draws and one of them has five Phase 3 transaction days.

---

**Figure 2: Cross-Item Comparison — Scarcity Premium Erosion After Official Re-release**

![Figure 2 — Cross-Item Overlay on τ axis aligned to T2 = Day 0](figures/fig_02_combined_overlay.png)

*All six items plotted on a common τ axis (T2 = Day 0). Solid lines = full-window items (A, C, D, E); dashed lines = right-censored items (B, F). Smoothed via 7-point rolling median. Item F pre-T2 data extends to τ = −287 (left edge truncated at −175 for display). The green line (Item C) shows the sharpest Phase 3 step-down at T2. The lines for Items A, B, and F are already below baseline = 1.0 before T2, Item D's line falls below it in the last days before T2, and Item E's line stays above it until about τ = +65. Item F's line rises back above baseline at its last observation (τ = +24).*

---

## 5. Conclusion

This paper investigated the price dynamics of discontinued Japanese IP-based physical collectibles traded on Mercari Japan's C2C secondary market following official re-release events — supply shocks to items previously priced as scarce. Using a dual-anchor event study framework (T1: announcement date; T2: physical availability date), we tracked normalized transaction price trajectories across a portfolio of six items spanning three event phases: a pre-announcement baseline (Phase 1), an anticipation window (Phase 2), and a post-availability period (Phase 3). Of the 439 clean transactions produced by a novel two-pass multimodal LLM validation pipeline designed to resolve systematic bundle-sale noise in C2C transaction data, 337 lie inside the event windows, pass a final Phase 3 outlier filter, and enter the analysis.

### 5.1 Summary of Principal Findings

The central finding is clear: **official re-releases materially and persistently erode secondary-market scarcity premiums.** Five of six portfolio items exhibit below-baseline normalized prices in Phase 3, with mean erosion ranging from 5.7% (Item E, Blind-Box Badge; 12.6% without the final Phase 3 outlier filter) to 41.6% (Item C, Plush Mascot). The case with the largest sample — Item C, with 207 Phase 3 transactions over 68 transaction days — documents a stable 42% erosion: the new price level is already in place at the first retained post-release transactions (τ = +2) and is maintained without further deterioration for the remainder of the observation window. Part of the decline occurs in the eight days between the announcement and the release.

Equally informative is the cross-phase decomposition enabled by the dual-anchor design. For the five items with both Phase 1 and Phase 2 data (A, B, C, D, and E; Item F has no Phase 1 observations), Phase 2 normalized prices are below Phase 1 levels, providing consistent evidence for an **anticipation effect**: secondary-market participants begin pricing in the forthcoming supply expansion at the T1 announcement, before physical stock becomes available. The magnitude of this anticipatory adjustment varies from −6.8% (Item D, 98-day lead) to −33.5% (Item B, 69-day lead), suggesting that product-type demand elasticity and announcement credibility — not lead time alone — govern the speed of pre-release adjustment.

The single exception by mean, Item F (Lottery Plush, Phase 3 mean +9.1%, median −8.2%), is inconclusive. It has only five Phase 3 transaction days, and its prices were already lower in the three weeks before T2 than earlier in Phase 2. Its re-release was a lottery in which buyers could not buy the item directly (Section 4.6), and the present data cannot show whether the **format of a re-release** changes the secondary-market price impact.

### 5.2 Theoretical Interpretation

The results connect meaningfully to the three theoretical frameworks outlined in Section 2. With respect to scarcity rents (Section 2.1), the findings confirm that secondary-market collectibles premiums are not permanent — they are contingent on the maintenance of supply constraints, and a credible re-release event is sufficient to push prices 40%+ below the pre-release baseline within days of physical availability. The scarcity premium is therefore better understood as a *contingent rent* — a price wedge that survives only so long as the supply constraint remains operative — rather than a permanent valuation premium embedded in the asset's perceived collectible identity.

With respect to information disclosure and efficient markets (Section 2.2), the evidence for an anticipation effect in Phase 2 supports the view that even thin, illiquid C2C secondary markets respond to credible public announcements. Prices begin adjusting before T2 in all items for which sufficient Phase 2 data exists. The frictions described in Section 2.2 — thin trading, anchoring, and delivery uncertainty — appear to slow but not prevent pre-release adjustment: Phase 2 mean prices are below Phase 1 across all comparable items, but the adjustment is incomplete (post-T2 prices remain materially below Phase 2 levels for most items), consistent with the residual uncertainty about supply quantum resolved only upon physical availability.

With respect to C2C market structure (Section 2.3), the platform's closed intermediary role — price formation governed entirely by atomistic seller behavior — does not prevent efficient collective response to supply information. The stability of Item C's Phase 3 price sequence (low inter-day variance over 68 transaction days) suggests that the C2C market, once informed by the shock event, coordinates around a new pricing norm without systematic centralized intervention.

### 5.3 Methodological Contribution

We introduce a reproducible **two-pass multimodal LLM validation pipeline** for bundle-sale detection and per-unit price reconstruction in C2C marketplace transaction data. The key architectural innovation — separating purity classification (dual-image call) from quantity counting (single-image call) — resolves a recurring failure mode in single-pass vision-language model inference that our prompt revisions did not fix, in which the presence of the reference image led the model to overcount units at temperature = 0. In two hand-checked random samples of 11 listings each, the pipeline classified 11 of 11 and 10 of 11 correctly, with no false positives, and the earlier quantity errors did not recur. The general methodology — applying VLM visual reasoning to listing-quality validation against a reference SKU image — has broad applicability to any empirical market microstructure study that relies on C2C or B2C listing data, whether collected directly from platforms or through aggregators such as aucfan, where listing heterogeneity and bundle noise are endemic problems that text-based cleaning cannot resolve.

### 5.4 Limitations

The present study carries several important limitations. The most fundamental is the absence of an untreated comparison group: the design is a single-group event study that compares each item's prices before and after its own re-release. Without comparison items that were not re-released, the estimates cannot rule out concurrent trends, such as a gradual decline in an IP's popularity, that would have lowered prices regardless of the supply event. Relatedly, while the timing of each re-release is set by the manufacturer, the decision to re-release a given item may respond to accumulated demand, so the selected items are not a random sample of collectibles. Beyond identification, the pre-event baseline combines Phase 1 and Phase 2 observations for every item (Phase 2 only for Item F), so no item has a pure-scarcity baseline. The measured Phase 3 erosion is benchmarked against an already partially adjusted reference, likely understating the full shock magnitude. Item D belongs to a badge series with several designs of the same character; the hand checks covered four of its listings, all classified correctly, but not every retained listing was checked. Finally, the small portfolio size (six items), mixed censoring status (two right-censored items), and low Phase 3 transaction counts for most items (median $n_{\text{Phase 3 txns}} = 7$, excluding Item C's 207) limit the statistical power available for cross-sectional hypothesis testing. All quantitative findings should be read as indicative rather than definitive.

### 5.5 Directions for Future Research

Four extensions merit priority. The most direct improvement to identification is a difference-in-differences design: pairing each re-released item with comparable items from the same IP and product format that were not re-released during the window would separate the supply-shock effect from IP-level demand trends. Beyond this, replication with a larger portfolio — ideally with balanced representation across release types (direct sale versus random draw), price tiers, and IP categories — would substantially increase the statistical power available for cross-sectional analyses. Whether announcement lead time is related to the size of the Phase 3 decline cannot be judged from six items and could be tested with a larger sample. Extending post-T2 observation windows beyond 120 days would test whether scarcity premiums eventually recover as re-released inventory is absorbed by collectors and resold units reenter the secondary market — a question with direct implications for the duration over which the supply shock effect persists. Finally, applying the dual-anchor framework to items for which the re-release is subsequently *canceled* would separate the announcement component of the supply shock from the realization component, giving a cleaner view of the information channel than the current design permits.

---

## Appendix A: Individual Item Price Trajectories

The following panels provide high-resolution, per-item price trajectory charts. Each panel includes: scatter points (filled = reliable days with n ≥ 3 transactions; hollow = sparse days with n < 3), a 7-point rolling median trend line, T1/T2 event markers, and phase shading.

**Figure A-A: Item A — Posable Figure**
![Item A](figures/fig_asset_a.png)

**Figure A-B: Item B — Acrylic Stand** *(right-censored at τ = +50)*
![Item B](figures/fig_asset_b.png)

**Figure A-C: Item C — Plush Mascot** *(T1 eight days before T2)*
![Item C](figures/fig_asset_c.png)

**Figure A-D: Item D — Holographic Badge**
![Item D](figures/fig_asset_d.png)

**Figure A-E: Item E — Blind-Box Badge**
![Item E](figures/fig_asset_e.png)

**Figure A-F: Item F — Lottery Plush** *(right-censored at τ = +71; pre-T2 extends to τ = −287)*
![Item F](figures/fig_asset_f.png)

---

*Transaction records were exported from aucfan. Item names are withheld, and no information about individual buyers or sellers is reported.*
