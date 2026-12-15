# Manufacturer Re-releases and Resale Prices of Discontinued Collectibles: Evidence from a Japanese C2C Marketplace

**Xinlin Hu**
*This version: December 2026. Data collection cutoff: July 31, 2026.*

---

## Abstract

This paper studies what happens to the resale price of a discontinued collectible when its manufacturer re-releases it. We use an event study with two dates, the public announcement date (T1) and the physical availability date (T2). We align each item on T2 (Day 0) and follow transaction prices from 90 days before T1 to at most 141 days after T2, for six items of Japanese character merchandise traded on a consumer-to-consumer (C2C) marketplace. Our identification relies on the timing of official re-releases, which is set by manufacturers' production and marketing schedules rather than by short-run movements in secondary-market prices. The decision to re-release a given item may itself reflect accumulated demand, and the design has no untreated comparison group (Section 5.4). To remove bundle listings and recover unit prices, we use a two-pass procedure built on a vision-language model. A full hand check of one item shows that the model miscounts large lots. We find that prices fall after T2 in four of the six items, whose Phase 3 (post-availability) mean prices are 5.7% to 41.6% below baseline. The other two show no clear decline (Sections 4.3 and 4.6). The largest sample is Item C (Plush Mascot, announced eight days before availability, 207 Phase 3 transactions). Its price settles 42% below baseline, a level already reached two days after release. Prices had already fallen in the days between the announcement and the release. In four of the five items with transactions both before the announcement and between announcement and availability, prices are lower in the latter period, consistent with an anticipation effect. The timing of the announcement and the selling format are both decisions of the manufacturer, and the results raise the question of how these decisions shape resale prices.

**Keywords:** re-release, resale price, secondary markets, event study, collectibles, C2C marketplaces, pre-order, random-draw selling

---

## 1. Introduction

Character merchandise in Japan, such as figures, acrylic stands, plush toys, and badges, is often sold in a single run and then not offered again for months or years. Many items are sold by pre-order or made to order: the manufacturer takes orders during a fixed window, produces what was ordered, and then stops selling the item. Others are sold from a fixed stock until it runs out. Under either arrangement, some items are sold through a random draw, in which the buyer pays for a draw and receives one of several items at random. Once the sale has ended, a buyer who wants the item can obtain it only from other consumers, on consumer-to-consumer (C2C) marketplaces such as Mercari Japan.

On these marketplaces a discontinued item often trades above its original retail price, a gap we call the scarcity premium. The premium rests on two facts: the item cannot currently be bought from the manufacturer, and nobody knows when it will be sold again. Collectibles like these are durable goods, because they are displayed and not used up. An old insight from the theory of durable goods explains why the second fact matters. Units that a firm sells later affect the value of the units it has already sold, so what buyers expect about future supply is part of what an existing unit is worth (Coase 1972, Bulow 1982, Waldman 2003). A limited edition is one way for a firm to commit to a cap on future quantity (Waldman 2003). Character merchandise is usually sold with no such commitment: the manufacturer says neither that the item will never be made again nor when it will be.

Resale prices matter to the manufacturer because buyers, when they buy, take into account the price at which they can later resell (Chevalier and Goolsbee 2009). Whether a resale market helps or hurts the original seller is not settled in theory (Su 2010, Cui et al. 2014). One empirical estimate, for a retailer of limited-edition apparel that never restocks, is that resellers lower its profit by 5.8% (Steele et al. 2025).

A re-release is where the two sides meet. For the secondary market it is a supply shock with two dates, the day the manufacturer announces it and the day the new units arrive. For the manufacturer it is a decision: whether to re-release an item, when to announce it, and how to sell it. Which items are re-released is not random. Manufacturers plausibly re-release items for which they see demand, including demand that shows up in resale prices. This paper therefore describes how resale prices moved around these re-releases. It does not estimate what a re-release would do to an item chosen at random.

The study closest to what we measure is Williams et al. (2024). They study a 1995 reprint of Magic: The Gathering cards using quarterly retailer price quotes and a difference-in-differences design, and find that original printings of the reprinted cards lost 34% of their price relative to cards from the same sets that were not reprinted. Our setting differs in four ways. The goods are character merchandise, not trading cards. Our data are individual transactions dated to the day, so we can separate the announcement of a re-release from the arrival of its units. In their setting reprints can be told apart from originals and the prices are those of the originals, whereas our re-released units cannot be told apart from the originals, so we observe one resale price for both. And our six re-releases were sold in different formats, four directly and two through random draws (Table 1). Their design has a comparison group of cards that were not reprinted. Ours does not (Section 5.4).

This paper makes three contributions.

1. **Evidence on resale prices after a re-release.** Using transaction-level data for six items, we document that resale prices fell after the new units arrived in four of them, by 5.7% to 41.6% relative to the pre-release baseline. One item shows no clear decline once its unit counts are corrected by hand, and one is inconclusive.

2. **A two-date event study design.** We date both the announcement (T1) and the arrival of the new units (T2), and we report the price change between announcement and arrival separately from the change after arrival.

3. **A two-pass LLM procedure for cleaning C2C listings, checked in full by hand for one item.** A vision-language model first judges whether a listing shows only the target item and then counts the units. We checked every retained listing of one item by hand, and the check shows that the model we used, GPT-4o mini, miscounts large lots (Section 3.5.4).

The remainder of the paper is organized as follows. Section 2 describes how these goods are sold, the event study approach, and the marketplace. Section 3 describes the data, the event study design, and the cleaning procedure. Section 4 presents the findings. Section 5 concludes.

## 2. Background

### 2.1 Selling Formats and the Scarcity Premium

Much character merchandise is sold by pre-order or made to order: the manufacturer collects orders during a fixed window and produces afterward, a form of advance selling in which the orders received inform how much to produce (Boyacı and Özer 2010). Four of the six re-releases studied here took orders before delivery, three directly (Items A, B, and D) and one through an online lottery (Item F), and the other two (Items C and E) were sold from stock (Table 1). A large part of the literature on scarce products studies scarcity that firms create on purpose, for example to signal quality (Stock and Balachander 2005). The scarcity here arises differently: an item becomes unavailable because its sales window has ended or its stock has run out.

A buyer who missed the sale can buy only from other consumers, and the resale price can exceed the original retail price. By the durable-goods argument in Section 1 (Waldman 2003), this premium depends on what buyers expect about future supply. If buyers expected new units of the same item soon, few would pay much above retail today. A premium is consistent with buyers who do not expect new units of the item in the near term and cannot tell when they will come. An announced re-release replaces that uncertainty with a date.

### 2.2 Event Studies and the Two Dates of a Re-release

We measure the price response with an event study. The approach rests on the idea that the effect of an event shows up in prices soon after it becomes known, so prices before and after it can be compared (MacKinlay 1997). Event studies are also used in operations management, for example to measure how announcements of supply chain disruptions affect shareholder wealth (Hendricks and Singhal 2003).

A re-release has two dates. At T1 buyers and sellers learn that new units are coming and when. At T2 the units arrive. Two features of this market may keep prices from adjusting fully at T1. Trading is thin, with many days on which an item does not trade at all, so a price change can be observed only when a transaction occurs. And until the units arrive, buyers and sellers cannot be sure that the manufacturer will ship on schedule or how many units will become available. For these reasons we report the price change between T1 and T2 separately from the change after T2.

### 2.3 The C2C Marketplace

The transactions we study take place on Mercari Japan, a C2C marketplace. Sellers set their own prices, and a transaction occurs when a buyer accepts a listed price or the two agree on another one. The platform does not set prices, but its rules for search, matching, and trust shape which transactions occur (Einav et al. 2016). One feature of this market matters for what follows: the number of units of a discontinued item in existence does not grow when its price is high. Only the manufacturer can add units, and it does so through a re-release.

## 3. Data & Methodology

### 3.1 Data Sources and Sample Construction

Transaction-level price data were sourced from aucfan.com, a third-party price history aggregation service that tracks completed transactions across major Japanese C2C marketplaces, including Mercari Japan. The service provides access to historical listing-level records (transaction price, transaction date, listing title, thumbnail image URL, and item page URL), which were exported as timestamped CSV files and stored per item in a hierarchical directory structure (`data_raw/{asset_id}/`). The data coverage reflects aucfan's full transaction history for each queried search term, subject to the platform's retention window; the data collection process for this study was concluded on July 31, 2026, which constitutes the right-censoring boundary for all post-T2 observation windows.

We selected a sample of six items in four product formats (figure, acrylic stand, plush toy, and pin badge), listed in Table 1:

**Table 1: Items, Re-release Formats, and Event Dates**

*Panel A: Re-release format*

| Item | Type | Re-release format | Buyer can choose this item | Re-release price |
|---|---|---|---|---|
| Item A | Posable Figure | Pre-order through the official store | Yes | ¥6,800 |
| Item B | Acrylic Stand | Pre-order | Yes | ¥1,595 |
| Item C | Plush Mascot | Stock sale (restock) | Yes | ¥1,540 |
| Item D | Holographic Badge | Made to order | Yes | ¥440 |
| Item E | Blind-Box Badge | Stock sale in two batches (March 5 and March 18), marked limited quantity; blind box | No (six designs, equal odds) | ¥550 per box |
| Item F | Lottery Plush | Online prize lottery (draws bought online; prizes shipped later) | No (about 6% per draw) | ¥1,320 per draw |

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


We selected items whose previous release had arrived about six months or more before the announcement of the re-release studied here. We also selected items whose re-released units cannot be told apart from the original units, so resale prices after T2 are prices for the two together. The six items differ in product format and price tier, from a posable figure (Item A) to a holographic badge (Item D) and a lottery plush toy (Item F).

All items are referred to by the labels Item A through Item F throughout this paper. Item names are kept only in internal data files and are withheld from published outputs.

### 3.2 Two-Date Event Study Design

We adopt a **two-date event study** framework, identifying two event dates for each item:

- **T1 (Announcement Date):** The date on which the manufacturer or official distributor publicly disclosed the re-release, typically via official social media channels or licensed retailer announcements. From this date the market knows that new units are coming.
- **T2 (Physical Availability Date):** The date on which re-released units became physically accessible to consumers through primary retail channels (in-store availability or fulfillment of pre-orders). T2 marks the onset of *material supply expansion*.

All price observations are expressed on a **relative time axis** $\tau = \text{calendar date} - T2$, with T2 defined as Day 0. This alignment removes calendar-date heterogeneity across items and enables superimposable cross-item comparison of price trajectories. Under this parameterization, T1 corresponds to a negative relative day $\tau_{T1} = T1 - T2 < 0$ for all six items.

The **primary event window** spans from 90 days prior to T1 through the item-specific post-availability cutoff: $`\tau \in [\tau_{T1} - 90,\ \tau_{\max}]`$, where $`\tau_{T1} = T1 - T2`$ (a negative integer) and $`\tau_{\max}`$ is the item-specific post-availability cutoff (`max_post_day` in the code). The cutoff has a target of +120 days after T2 and reflects each item's data availability (see Table 1); the three exceptions are described in Section 3.5.2. The 90-day pre-T1 window is defined as Phase 1 (pre-announcement baseline); the T1-to-T2 interval constitutes Phase 2 (anticipation period); and $\tau \geq 0$ defines Phase 3 (post-availability). All pre-T2 observations ($\tau < 0$, combining Phase 1 and Phase 2 where applicable) form the baseline estimation pool; full details of the baseline construction are provided in Section 3.6.

### 3.3 Data Cleaning and Outlier Treatment

The raw transaction dataset comprised 954 observations across the six items following global deduplication. Data cleaning proceeded through three sequential stages.

**Stage 1: LLM purity classification** (described in detail in Section 3.4) was applied uniformly to all transactions. Listings classified as impure (bundles combining the target SKU with unrelated items, or items that did not match the reference product's SKU identity) were excluded from the analytical sample. Listings containing several units of the target SKU alone were retained, and their prices were divided by the unit count (Section 3.4). A keyword-based title pre-filter was applied prior to any API call; the filter flags listings containing explicit bundle indicators such as 詰め合わせ (assorted lot), 福袋 (lucky bag), and アソート (assortment). In the final production run, zero rows were hard-filtered at this stage because none of the exported listing titles contained these terms; all bundle detection was therefore performed by the visual classifier. Of the 954 raw transactions, 478 (50.1%) were classified as impure and removed, yielding 476 LLM-pure rows. The classifier is designed to be conservative (favoring exclusion over inclusion) to preserve price series integrity.

**Stage 2: IQR-based outlier treatment and recovery** began with a per-item Tukey fence (1.5 × IQR) applied to the per-unit prices of all LLM-pure rows, with all event phases pooled. This fence removed 48 observations (10.1% of LLM-pure rows), leaving 428 rows. For items with many low-priced post-release transactions, the pooled fence also removed genuine high-price pre-T2 transactions, which would artificially compress the very baseline against which supply shock effects are measured. A supplementary recovery pass therefore re-examined 58 candidate rows, defined as listings absent from the clean set (whether excluded by the classifier or by the fence) whose raw price exceeded the item's upper fence and whose transaction date was before T2 and no more than 90 days before T1. These rows were classified again by the LLM without any IQR constraint; 11 were classified as pure and reinstated (two for Item A, eight for Item C, and one multi-unit lot for Item D), giving 439 transactions in the clean dataset.

**Stage 3: Event-window restriction and Phase 3 fence** takes place in the analysis itself. Only transactions inside each item's event window (Section 3.2) enter the analysis, which leaves 348 of the 439 clean transactions. Within the window, a second per-item Tukey fence (1.5 × IQR) was applied to Phase 3 transactions only ($\tau \geq 0$), for items with at least four Phase 3 transactions. Pre-T2 transactions were intentionally left unfiltered at this stage, because pre-release prices are structurally higher than post-release prices. This fence removed 11 further observations, so 337 transactions enter the analysis in Section 4. Nine of the 11 are for Item C. Eight of these were priced at ¥5,555 or ¥5,650, just above the upper fence of ¥5,554, and one at ¥3,750, below the lower fence of ¥3,778. The other two are for Item E, at ¥888 and ¥800, below its lower fence of ¥1,059. Removing them barely changes Item C's Phase 3 mean (0.584 either way) but raises Item E's from 0.874 to 0.943, so Item E's result is sensitive to this step (Section 4.4).

### 3.4 Multimodal LLM Validation Pipeline

A recurring problem in C2C marketplace data is the **bundle-sale listing**: a single listing that packages multiple units of the target item, or combines the target item with unrelated items, at a single aggregate price. If ingested without correction, bundle listings introduce upward-biased per-unit price observations that contaminate the estimated price trajectory. Text-only heuristics are insufficient for reliable identification, since listing titles routinely omit quantity information or use ambiguous phrasing; reliable disambiguation requires visual inspection of the product photograph.

We address this through a dedicated **multimodal LLM validation pipeline** with the following design components.

#### 3.4.1 Image Resolution Upgrade

Early-stage data collection retrieved the default CDN thumbnail associated with each listing (approximately 240 px compressed). For the production pipeline, we resolved all thumbnails to original full-resolution product photographs (1080 × 1080 px) via a deterministic URL transformation applied to Mercari Japan's content delivery network. Full-resolution images show more detail than thumbnails for both SKU identity assessment and quantity counting, particularly for small items such as pin badges, whose multi-unit arrangements are hard to see in thumbnails.

#### 3.4.2 Text Context Anchor System

Each API call incorporates three structured text fields extracted from item configuration and listing data:

- **Reference product name** (`jp_name`): the official Japanese product name of the target SKU, used to anchor the model's identity judgment to the specific character, franchise, and series.
- **Reference product type** (`product_type`): the product category (e.g., *ぬいぐるみ・マスコット* for plush mascots, *缶バッジ* for pin badges), providing a categorical anchor that helps discriminate between visually similar items of different product types sold under the same IP.
- **Listing title** (`title`): the seller's own title text, which may contain supplementary condition descriptors, character names, or lot-size signals not discernible from the photograph.

When textual and visual signals conflict, for instance when a listing title carries an inflated keyword list (*keyword stuffing*) that names several product types, the pipeline gives precedence to the visual evidence. This prevents false-impure classifications driven by title-level noise.

#### 3.4.3 Model Selection

The VLM used in production is GPT-4o mini, accessed via the OpenAI API at temperature = 0, which makes outputs more repeatable but, according to OpenAI's documentation, does not guarantee identical outputs across calls. An earlier iteration employed a lighter model (GPT-4.1 nano); we moved to GPT-4o mini because, in our trials, the lighter model accepted visually similar items within the same franchise as the target item (false positives), for example different character variants within a badge series that differ in colorway and facial design but share the same format and packaging. With GPT-4o mini, the two hand-checked samples described in Section 3.4.4 contained no false positives.

#### 3.4.4 Two-Pass Architecture

The pipeline makes two independent API calls for each qualifying transaction. This design was motivated by a recurring failure mode in single-call implementations that prompt revisions did not fix.

**Design motivation.** In our tests at temperature = 0, GPT-4o mini repeatedly made the same counting error. When two photographs showing the same product category in comparable packaging were submitted in a single multi-image prompt, the model returned `quantity = 2` for a listing that showed one unit. An example is a reference image of a plush mascot in a transparent bag submitted with a listing photograph of the same type of plush mascot in a similar bag. Five rounds of prompt revision, covering explicit counter-instructions, chain-of-thought quantity-reasoning scaffolding, asymmetric image labeling, and role-differentiated image descriptions, did not correct the error.

**Architecture.** The two-pass solution decouples the classification tasks that caused the visual confusion:

- **Call 1: Purity Classification** (`_call_vision_api`): Receives both the reference image (Image A, the official product photograph) and the listing photograph (Image B), together with the three text context fields. The model returns a structured JSON response `{"is_pure": bool, "reason": str}` classifying whether the listing represents a single-SKU, target-matching item. Listings with `is_pure = False` are excluded from the sample; no further API call is made.

- **Call 2: Quantity Counting** (`_count_items_api`): Triggered *only* when Call 1 returns `is_pure = True`. Receives *only* Image B (the listing photograph), without any reference image. The model returns `{"quantity": int}` representing the number of complete, independently saleable units visible in the photograph. Without the reference image, the over-counting error did not recur in the listings we checked.

Per-unit prices are then recovered as:

```math
P_{\text{unit}} = \frac{P_{\text{raw}}}{q_{\text{LLM}}}
```

where $`P_{\text{raw}}`$ is the listing's transaction price (`price_raw`), $`q_{\text{LLM}}`$ is the unit count returned by Call 2 (`llm_quantity`), and $`P_{\text{unit}}`$ is the resulting per-unit price (`true_unit_price`).

This decomposition ensures that purity judgment benefits from comparative visual context (both images) while quantity counting is free from cross-image reference confusion (one image only). Because errors in the output of a large language model cannot be assessed without a hand-labeled validation sample (Ludwig et al. 2026), the two-pass architecture was checked by hand on two random samples of 12 listings (two per item, drawn with seed = 42 and seed = 7). In each sample one listing returned an API error, leaving 11. All 11 were classified correctly at seed = 42, including the four listings that the single-call version had miscounted as two units. At seed = 7, 10 of 11 were correct, with one false negative and no false positives. Only one of the retained listings in these samples was a multi-unit lot (five units), so the checks did not cover lots of six or more units (Section 3.5.4).

#### 3.4.5 Known Limitations: False Negatives

The pipeline is prone to **false negative** errors, in which genuine single-unit, target-matching listings are classified as impure because sellers photograph the same product in different ways. Differences in background color, lighting angle, or packaging presentation (for example, a product photographed against a gray fabric backdrop rather than the plain white background used in the reference image) can cause the model to infer a "different design" and return `is_pure = False`. In the seed = 7 sample, one Item C listing exhibited this pattern. It is one of four Item C listings checked across the two samples, which is too few to estimate a false negative rate. No false negatives were observed among the listings checked for the remaining five items. False negatives reduce the analytical sample size but do not add wrong prices to the series. Whether the excluded listings differ in price from the retained ones was not tested. Item C still has the largest clean sample of the six items (251 observations).

### 3.5 Data Nuances and Sample Limitations

#### 3.5.1 Short Lead Time: The Case of Item C

Item C has the shortest lead time in the sample. Its return to stores on December 19, 2025 (T2) was announced on the official store's social media account on December 11 (T1), eight days earlier.

With only eight days between T1 and T2, Phase 2 contains three transaction days (τ = −5 to −3, normalized prices 0.75–0.84, one to two transactions per day). Their mean of 0.795 is 29.3% below the mean of the five Phase 1 transaction days (1.123). Because these Phase 2 days enter the baseline pool, they lower the baseline mean, so Item C's Phase 3 decline is smaller when measured against the pooled baseline (−41.6%) than against the Phase 1 mean alone (−48.0%). The thin trading on these days limits what can be said about how quickly prices responded to the announcement.

#### 3.5.2 Right-Censored Observations: Data Collection Cutoff of July 31, 2026

The data collection process for this study was terminated on July 31, 2026, imposing a hard right-censoring boundary on all post-T2 observation windows. For items with late T2 dates, this constraint shortens the observable post-event window:

- **Item B** (T2: 2026-06-11): post-event window truncated at +50 days (~42% of the target +120-day window).
- **Item E** (T2: 2026-03-12): observable window extends to +141 days, fully covering the target +120-day window; effectively complete despite the cutoff. Unlike the other complete items, Item E's window was extended beyond +120 days because trading was sparse and five retained transaction days fall between τ = +121 and τ = +137. Capping the window at +120 changes the Phase 3 mean from 0.943 to 0.954 (−5.7% to −4.6%) and does not alter the qualitative result.
- **Item F** (T2: 2026-05-21): post-event window truncated at +71 days (~59% of the target +120-day window).

For right-censored items, we do not extrapolate beyond the observed data. Instead, we confine inferences to the truncated observation period and note explicitly where the absence of full-window data limits comparability with uncensored items. The first weeks after T2 are observed for every item, so the right-censored samples still capture the initial price response.

#### 3.5.3 Phase 1 Baseline Sparseness and Anticipation-Period Contamination

A structural limitation of the dataset is the small number of Phase 1 (pre-announcement, $`\tau \in [\tau_{T1} - 90, \tau_{T1})`$) transactions for most items. The IQR-based cleaning step, which is needed to remove post-release low-price anomalies, has the side effect of excluding some genuine high-price pre-event transactions when the combined-phase price distribution is used to calculate the fence. After recovery via the supplementary recovery pass (Section 3.3), usable Phase 1 transaction days per item remain sparse: Item A (1 day), Item B (8 days), Item C (5 days), Item D (7 days), Item E (5 days), Item F (0 days, as all observable pre-T2 data falls within the T1→T2 Phase 2 window given $\tau_{T1} = -294$).

Because Phase 1 data are too sparse to construct a pre-announcement baseline for some items (Item A has one Phase 1 transaction day and Item F has none), the baseline mean $\bar{P}_{i}^{\text{pre}}$ is computed for all six items across *all* pre-T2 transaction days ($\tau < 0$), pooling Phase 1 and Phase 2 observations. This means the baseline incorporates the anticipatory price adjustment that occurs during Phase 2, after the T1 announcement has already signaled the forthcoming supply expansion. The practical consequence is that measured Phase 3 normalized declines are benchmarked against an already partially adjusted baseline, and therefore *understate* the total decline relative to the pre-announcement price level.

#### 3.5.4 Item D: Several Designs per Character and Multi-Unit Lots

Item D (Holographic Badge) is one design of one character in a made-to-order badge series in which the same character appears in several designs that share the same format and packaging. Most of Item D's observations are multi-unit lots. Of the 46 transactions in the event window, 35 contain more than one badge (up to 30), and their unit prices are the lot price divided by the unit count returned by the classifier (Section 3.4).

After the analysis was complete, we checked all 60 retained Item D listings by hand against their photos, titles and descriptions. No errors were found among the 35 listings that the model counted as five or fewer units. Among the 25 that it counted as six or more, the model's count was wrong in 14, and three others showed a different design of the same character. One of the miscounts is the τ = −100 lot marked in Figure 1 (Panel D). Its description states 15 units, not the 8 the model returned, so its unit price is about ¥467, not ¥875. It was among the 11 high-priced records reinstated by the recovery pass (Section 3.3). Holding the rest of the pipeline fixed, replacing the model's counts with the hand counts and dropping the three listings of another design moves Item D's mean post-release price from 0.87 to 0.99 of its baseline. The 13.3% decline shown for Item D is therefore largely a product of counting errors, and we do not treat Item D as an item whose price fell. Large lots are rare in the other items. Only two listings outside Item D were counted as six or more units, both in Item E, and correcting the one miscount among them moves Item E's post-release level from 0.943 to 0.949.

### 3.6 Price Normalization: Indexation to Baseline Mean

To facilitate cross-item comparison despite heterogeneous absolute price levels, which differ by a factor of about 20 across the sample, we employ **indexation to the pre-event baseline mean**. For each item $i$, daily median transaction prices are expressed as a ratio relative to the item's baseline mean price:

$$\tilde{P}_{i,\tau} = \frac{P_{i,\tau}}{\bar{P}_{i}^{\text{pre}}}$$

where $P_{i,\tau}$ denotes the daily median transaction price of item $i$ at relative day $\tau$, and $\bar{P}_{i}^{\text{pre}}$ denotes the mean of daily median prices across all pre-T2 transaction days for item $i$. Formally:

$$\bar{P}_{i}^{\text{pre}} = \frac{1}{|D_i^{\text{pre}}|} \sum_{\tau \in D_i^{\text{pre}}} P_{i,\tau}$$

where $D_i^{\text{pre}} = \lbrace \tau < 0 : \tau \text{ has at least one clean transaction for item } i \rbrace$ is the set of pre-T2 transaction days. This **equal-day-weighting** scheme gives each calendar day a single vote in the baseline calculation, regardless of the number of individual transactions on that day. The alternative, computing the mean directly over individual transactions, would allow a single high-frequency trading day with many transactions to disproportionately anchor the baseline, which is particularly undesirable given the heterogeneous transaction density across the pre-event period.

Under this indexation, the mean normalized price over the baseline period equals 1.0 by construction; individual pre-T2 days may fall above or below 1.0. Post-event values carry a direct economic interpretation: a value of $\tilde{P}_{i,\tau} = 0.60$ indicates that the item's transaction price has declined to 60% of its pre-shock baseline, that is, to 40% below baseline. Throughout the paper, "erosion" refers to this percentage decline in price relative to baseline. Values above 1.0 would indicate transient price appreciation relative to the baseline reference.

This formulation is preferred over min-max scaling for the present application because it (i) preserves a stable reference point regardless of intra-period price volatility, and (ii) avoids the boundary distortion and negative-value artifacts that arise under range-based normalization when post-event prices fall below the pre-event minimum.

**Important caveat on baseline composition.** For all six items, the pre-T2 baseline pool includes Phase 2 (post-announcement, pre-availability) observations in addition to Phase 1 (pre-announcement) observations (Section 3.5.3); for Item F it consists of Phase 2 observations only. The baseline mean therefore already reflects some degree of price adjustment that followed the T1 announcement. Measured Phase 3 normalized values should be interpreted as decline *relative to the announcement-period average baseline*, rather than relative to the pre-announcement price level.

## 4. Findings

The empirical analysis shows that resale prices fell after the official re-release in four of the six items. Items A, B, C, and E have below-baseline normalized prices during Phase 3 (the post-availability period), with Phase 3 mean erosion ranging from 5.7% to 41.6%. The other two do not show a clear decline. Item D's measured 13.3% decline is largely a product of unit-count errors (Section 3.5.4), and Item F (Lottery Plush) has only five Phase 3 transaction days and a Phase 3 median below baseline, so its result is inconclusive (Section 4.6). The size of the decline varies widely across items and is not ordered by announcement lead time; the items also differ in how each re-release was sold (Section 4.7).

**Table 2: Per-Item Summary of Normalized Price Dynamics**

| Item | Type | Baseline Mean | Pre-T2 Obs. | Phase 3 Mean | Change | Phase 3 Median | Last 30d Mean | Phase 3 Days |
|---|---|---|---|---|---|---|---|---|
| Item A | Posable Figure | ¥7,365 | 5 txns / 5 days | 0.705 | **−29.5%** | 0.720 | 0.529 § | 7 |
| Item B | Acrylic Stand | ¥2,074 | 12 txns / 11 days | 0.674 | **−32.6%** | 0.674 | 0.674 † | 1 † |
| Item C | Plush Mascot | ¥7,886 | 10 txns / 8 days | 0.584 | **−41.6%** | 0.579 | 0.563 | 68 |
| Item D ¶ | Holographic Badge | ¥498 | 25 txns / 21 days | 0.867 | **−13.3%** | 0.831 | 0.867 ‡ | 17 |
| Item E | Blind-Box Badge | ¥2,644 | 6 txns / 6 days | 0.943 | **−5.7%** | 0.916 | 0.835 | 16 |
| Item F | Lottery Plush | ¥9,800 | 19 txns / 15 days | 1.091 | **+9.1%** | 0.918 | 1.091 † | 5 |

*† Phase 3 contains only 1 (Item B) or 5 (Item F) transaction days; column values based on all available Phase 3 data. Item B right-censored at τ = +50 days. Item F right-censored at τ = +71 days.*
*‡ Item D's last-30-day mean (5 transaction days, τ = +101 to +118) coincides with its Phase 3 mean after rounding.*
*§ Item A's trailing 30-day interval contains only 1 observation day (τ = +113); this figure is the value of that single transaction, not a multi-day average.*
*¶ Item D's figures use the pipeline's unit counts. With hand-corrected counts its Phase 3 mean is 0.99 of baseline (Section 3.5.4).*

**Table 3: Phase Decomposition into Anticipation and Realization Effects**

| Item | Phase 1 Mean | Phase 2 Mean | Anticipation Effect (P2 vs P1) | Phase 3 Mean | Realization Effect (P3 vs P2) |
|---|---|---|---|---|---|
| Item A | 1.140 (1 day) | 0.965 (4 days) | −15.4% | 0.705 | −26.9% |
| Item B | 1.101 (8 days) | 0.732 (3 days) | **−33.5%** | 0.674 | −7.8% |
| Item C | 1.123 (5 days) | 0.795 (3 days) | −29.3% | 0.584 | −26.5% |
| Item D ¶ | 1.047 (7 days) | 0.976 (14 days) | −6.8% | 0.867 | −11.2% |
| Item E | 1.057 (5 days) | 0.714 (1 day) | −32.5% * | 0.943 | +32.1% * |
| Item F | — (0 days) | 1.000 (15 days) | — | 1.091 | +9.1% |

*\* Item E's Phase 2 consists of a single transaction day; both comparisons involving Phase 2 are indicative only.*
*¶ Item D's figures use the pipeline's unit counts. With hand-corrected counts its Phase 1, Phase 2, and Phase 3 means are 0.97, 1.02, and 0.99, so Phase 2 is not below Phase 1 (Section 3.5.4).*

**Figure 1: All-Item Price Trajectories (Normalized by Pre-T2 Baseline Mean)**

![Figure 1: Secondary Market Price Trajectories across all six items](figures/fig_01_all_assets_grid.png)

*x-axis: τ (days relative to T2 = Day 0); y-axis: normalized price (baseline = 1.0). Filled circles = reliable days (n ≥ 3 transactions); hollow circles = sparse days (n < 3). Solid line = 7-point rolling median. Vertical dashed-dot line = T1 (announcement); vertical solid line = T2 (release). Phase shading: blue = Phase 1, orange = Phase 2, green = Phase 3. [!] marks right-censored observation windows. Panel D is drawn from the pipeline's unit counts; the high point annotated at τ = −100 is a miscounted lot (Section 3.5.4).*

### 4.1 Item C: The Largest Sample and a Two-Step Decline

Item C (Plush Mascot) provides the largest sample of the six items. Its Phase 3 observation window spans 68 transaction days and encompasses 207 individual transactions, about 80% of all Phase 3 transactions across the six items (207 of 260) (Figure 1, Panel C; Appendix Figure A-C).

Prices fall in two steps. In the five Phase 1 transaction days before the announcement, normalized daily medians average 1.123. In the three Phase 2 transaction days between the announcement and the release (τ = −5 to −3), they are between 0.75 and 0.84, about 29% below the Phase 1 mean (Section 3.5.1). In the first two retained post-T2 transaction days (τ = +2 and τ = +3, corresponding to December 21 and December 22, 2025), the normalized daily median is approximately 0.564–0.569, roughly 43% below the pooled baseline and about 50% below the Phase 1 mean. The single τ = +1 transaction (¥5,555) lies just above the Phase 3 fence and is excluded (Section 3.3).

The new lower price level is also stable. Over the 68 Phase 3 transaction days, the rolling median normalized price remains confined to a narrow range of approximately 0.55–0.65, with a Phase 3 mean of 0.584 (−41.6%) and a trailing 30-day mean of 0.563 (−43.7%). The Phase 3 normalized series exhibits low variance, with no discernible further decline.

### 4.2 Item A: Prices Below Baseline Throughout Phase 3 (Posable Figure)

Item A (Posable Figure) trades below baseline throughout Phase 3, though sparse pre-event data (5 transactions across 5 days: 1 in Phase 1 and 4 in Phase 2) limits the precision of the baseline estimate (Figure 1, Panel A; Appendix Figure A-A). The T1→T2 lead time of 122 days provides an extended Phase 2 anticipation window; the mean normalized Phase 2 price (0.965) is already 15.4% below the single Phase 1 data point (1.140), suggesting that some anticipatory re-pricing occurred following the T1 announcement.

Phase 3 records 7 transaction days between τ = +29 and τ = +113, with all days having $n = 1$ transaction (reflecting thin trading). All seven observations are below baseline, between 0.53 and 0.81, but they move up and down within this range and do not show a steady decline. The Phase 3 mean normalized price is 0.705 (−29.5%); the final recorded observation (τ = +113) stands at 0.529 (−47.1%), the lowest point in the observation window. Given only one observation falls in the terminal 30-day interval (τ = +113 alone), this terminal value should be read as an *indicative endpoint* rather than a 30-day average: it is consistent with prices staying well below baseline, but the thin data prevent a precise estimate of the steady-state Phase 3 price.

### 4.3 Item D: No Clear Decline with Hand-Corrected Counts (Holographic Badge)

In the pipeline's output, Item D (Holographic Badge) has a Phase 3 mean of 0.867 (−13.3%), a Phase 2 mean 6.8% below its Phase 1 mean (0.976 against 1.047), and a Phase 3 mean 11.2% below its Phase 2 mean (Tables 2 and 3; Figure 1, Panel D; Appendix Figure A-D). These figures do not hold up against the hand check of all 60 retained listings (Section 3.5.4). With the hand counts and without the three listings of another design, the Phase 1, Phase 2, and Phase 3 means are 0.97, 1.02, and 0.99 of a corrected baseline of ¥472. Phase 2 is not below Phase 1, and the Phase 3 mean is within 1% of baseline.

Item D's re-release was made to order, and buyers could buy this specific item at a fixed retail price of ¥440 (Table 1). With the hand counts, its mean unit price is about ¥456 before the announcement, ¥480 between the announcement and the release, and ¥469 after the release, 4% to 9% above the retail price in each phase.

### 4.4 Item E: The Smallest Decline (Blind-Box Badge)

Item E (Blind-Box Badge) records the smallest Phase 3 erosion among the four items that fell, at 0.943 (−5.7%). This figure depends on the Phase 3 fence (Section 3.3), which removes two low-priced Item E transactions (¥888 at τ = +43 and ¥800 at τ = +140). Without the fence, the Phase 3 mean is 0.874 (−12.6%) and the median is 0.908 (−9.2%). The Phase 3 trajectory is noisier than for other items. Daily prices move above and below baseline for the first 90 days of Phase 3 (τ = +7 to +84, ranging from 0.68 to 1.32), as can be expected when most days have a single transaction. The 6 observation days between τ = +119 and τ = +137 yield a mean normalized price of 0.835 (−16.5%). With a lead time of 10 days, Phase 2 contains a single transaction (normalized price 0.714), which is too little to describe any pre-release adjustment. Overall, Item E's evidence is directionally consistent with a decline after the re-release but should be interpreted with caution given the high per-day variance and the potential influence of individual outlier transactions on aggregate statistics.

### 4.5 Item B: Largest Pre-Release Decline, Truncated Phase 3 (Acrylic Stand)

Item B (Acrylic Stand) is right-censored at τ = +50 days due to the data collection cutoff, and in practice contains only a single Phase 3 transaction day (τ = +34, $n = 1$), making Phase 3 trajectory inference infeasible. The single Phase 3 observation (normalized price 0.674) is directionally consistent with continued post-release erosion, but insufficient to characterize its dynamics.

What Item B shows most clearly is the price drop between announcement and arrival: the Phase 2 mean normalized price (0.732, across 3 transaction days) represents a −33.5% decline from the Phase 1 mean (1.101, across 8 days). This is the largest pre-release decline among the items with Phase 1 and Phase 2 data, and it followed an announcement made 69 days before T2. Whether this reflects the specific nature of the acrylic stand format, the credibility of this particular re-release announcement, or idiosyncratic demand characteristics cannot be determined from the present data, but the pattern is consistent with prices adjusting before the units arrive.

### 4.6 Item F: No Clear Phase 3 Decline (Lottery Plush)

Item F (Lottery Plush) is the only item whose Phase 3 normalized mean is above baseline, at 1.091 (+9.1%). Its Phase 3 median, however, is 0.918 (−8.2%). Three of the five Phase 3 transaction days are below baseline (0.77 to 0.92), and the mean is pulled up by the last two (τ = +13 and τ = +24, at 1.39 and 1.47). The data therefore show no clear Phase 3 decline for Item F, and no clear increase either.

**The lottery format.** Item F was sold through an online *kuji* (prize lottery). Buyers pay ¥1,320 per draw and receive one prize at random, a form of what the marketing literature calls probabilistic selling (Fay and Xie 2008). The plush is the top prize tier, which makes up 35% of draws, and it comes in six characters with equal odds, so a single draw yields Item F with a probability of about 6%. The re-release was a re-run of the same lottery. Unlike the re-releases of Items A to D, it did not sell this item at a fixed retail price, so no retail price sets a ceiling on its resale price. The number of draws sold is not public. The absence of a clear Phase 3 price decline is consistent with this, but five Phase 3 transaction days are too few to test it.

**Baseline composition.** Item F has a T1→T2 lead time of 294 days, the longest in the sample, and all observable pre-T2 data falls within Phase 2 (the earliest available transaction is at τ = −287). Pre-T2 prices fall into two periods. On the six transaction days between τ = −287 and τ = −64, prices are between ¥11,999 and ¥15,555, except for one transaction at ¥2,222 (τ = −113). On the nine transaction days between τ = −20 and τ = −3, daily medians are between ¥7,777 and ¥8,888. No transactions are observed between τ = −64 and τ = −20, so the data show that prices were lower in the three weeks before T2 than earlier in Phase 2, but not when the decline happened or how gradual it was. The baseline mean of ¥9,800 averages over both periods and does not represent the peak price. In Phase 3, the three transactions at τ = +13 and τ = +24 (¥12,999 to ¥14,444) are back at the earlier price level. The ¥2,222 transaction was checked against its listing photograph and is the same product, sold at an unusually low price, so it is kept in the data; excluding it would raise the baseline mean to ¥10,341 and change the Phase 3 mean to 1.034 (+3.4%) and the Phase 3 median to 0.870 (−13.0%).

**Sample constraints.** With only 5 Phase 3 transaction days and 6 total Phase 3 transactions, Item F's Phase 3 normalized mean carries high estimation uncertainty. No substantive statistical inference can be grounded in a five-observation sample, and the directional result may not survive replication with a more complete post-release observation window.

### 4.7 Cross-Sectional Patterns and Interpretation

Two overarching patterns emerge from comparing Phase 3 outcomes across the sample.

**Announcement lead time and the anticipation-versus-realization decomposition.** Lead times range from 8 days (Item C) to 294 days (Item F). For four of the five items with both Phase 1 and Phase 2 data (A, B, C, and E; Item D is the exception once its unit counts are corrected, Section 3.5.4), Phase 2 mean normalized prices fall below their respective Phase 1 means (Table 3), which is consistent with secondary-market participants pricing in the forthcoming supply expansion before physical availability. Lead time does not order the Phase 3 declines: the two shortest leads (Item C, 8 days; Item E, 10 days) have the largest and the smallest declines among the four items that fell (−41.6% and −5.7%). For Items A, B, and C, prices fall at the announcement and again after the units arrive, the two-step pattern that Section 2.2 leads us to expect.

The relationship between announcement lead time and anticipation magnitude is not monotone. Item B (69-day lead) exhibits the sharpest Phase 2 decline (−33.5%), Items E (10-day lead) and C (8-day lead) follow at −32.5% and −29.3%, and Item A (122-day lead) shows the smallest (−15.4%). The cross-item comparison is further complicated by the baselines: every item's Phase 3 normalized value is benchmarked against a baseline that already reflects partial anticipatory adjustment, to a degree that differs across items, so the Phase 3 values capture only the post-T2 component and understate the total decline from pre-announcement prices.

**Re-release format.** The re-releases differ in how they were sold: for Items A to D buyers could buy the specific item at a fixed retail price, whereas Items E and F were sold through random draws (Table 1). One reading of the results starts from this difference. When any buyer can order the specific item at retail, the retail price becomes a ceiling on its resale price once the new stock arrives. For the three items that buyers could order directly (Items A, B, and D), Phase 3 resale prices are at most 7% above retail (about 0.76, 0.88, and 1.07 times retail). Item D was already at that level before its re-release, so it had no premium to lose (Section 4.3). Item C was a stock sale, so its quantity was not set by orders, and its resale price fell by 41.6% but remains about three times retail. A random draw sets no such ceiling for a single item, because no price buys that item alone, and the two random-draw items show the smallest decline among the four items that fell (Item E, −5.7%) and no clear decline (Item F, Section 4.6). The six items also differ in product type, price tier, quantity limits, and sample size, so this reading remains tentative, and testing it requires a larger sample (Section 5.5).

**Figure 2: Cross-Item Comparison, Scarcity Premium Erosion After Official Re-release**

![Figure 2: Cross-Item Overlay on τ axis aligned to T2 = Day 0](figures/fig_02_combined_overlay.png)

*All six items plotted on a common τ axis (T2 = Day 0). Solid lines = full-window items (A, C, D, E); dashed lines = right-censored items (B, F). Smoothed via 7-point rolling median. Item F pre-T2 data extends to τ = −287 (left edge truncated at −175 for display). The green line (Item C) shows the sharpest Phase 3 step-down at T2. The lines for Items A, B, and F are already below baseline = 1.0 before T2, Item D's line (drawn from the pipeline's unit counts, Section 3.5.4) falls below it in the last days before T2, and Item E's line stays above it until about τ = +65. Item F's line rises back above baseline at its last observation (τ = +24).*

## 5. Conclusion

This paper examined how the resale prices of discontinued character merchandise on Mercari Japan moved around official re-releases. Using a two-date event study framework (T1: announcement date; T2: physical availability date), we tracked normalized transaction price trajectories across a sample of six items spanning three event phases: a pre-announcement baseline (Phase 1), an anticipation window (Phase 2), and a post-availability period (Phase 3). Of the 439 clean transactions produced by a two-pass LLM procedure that removes bundle listings and recovers unit prices, 337 lie inside the event windows, pass a final Phase 3 outlier filter, and enter the analysis.

### 5.1 Summary of Principal Findings

The main finding is that **resale prices fell after the re-release in four of the six items.** Their Phase 3 normalized prices are below baseline, with mean erosion ranging from 5.7% (Item E, Blind-Box Badge; 12.6% without the final Phase 3 outlier filter) to 41.6% (Item C, Plush Mascot). The case with the largest sample (Item C, with 207 Phase 3 transactions over 68 transaction days) documents a stable 42% erosion: the new price level is already in place at the first retained post-release transactions (τ = +2) and is maintained without further deterioration for the remainder of the observation window. Part of the decline occurs in the eight days between the announcement and the release.

Equally informative is the cross-phase decomposition enabled by the two-date design. For four of the five items with both Phase 1 and Phase 2 data (A, B, C, and E; Item F has no Phase 1 observations, and Item D is the exception once its unit counts are corrected, Section 3.5.4), Phase 2 normalized prices are below Phase 1 levels. This is consistent with an **anticipation effect**: secondary-market participants begin pricing in the forthcoming supply expansion at the T1 announcement, before physical stock becomes available. The size of this adjustment ranges from −15.4% (Item A, 122-day lead) to −33.5% (Item B, 69-day lead) and does not line up with lead time (Section 4.7).

Two items do not show a clear decline. Item D's measured 13.3% decline is largely a product of unit-count errors (Section 3.5.4). Item F (Lottery Plush, Phase 3 mean +9.1%, median −8.2%) is inconclusive. It has only five Phase 3 transaction days, and its prices were already lower in the three weeks before T2 than earlier in Phase 2. Its re-release was a lottery in which buyers could not buy the item directly (Section 4.6), and the present data cannot show whether the format of a re-release changes the secondary-market price impact.

### 5.2 Interpretation

The scarcity premium on a discontinued item rests on two facts: the item cannot currently be bought from the manufacturer, and nobody knows when it will be sold again. The original sale usually comes with no statement about whether or when the item will be sold again. Durable-goods theory holds that future supply affects the value of units already sold, so what buyers expect about the timing of new supply matters for today's resale price (Waldman 2003).

The announcement of a re-release turns that uncertainty into a date. This gives prices a reason to move at the announcement, before any new unit is available, and again when the units arrive. Section 4 shows both movements. In four of the five items with data in both periods, prices are lower between announcement and arrival than before the announcement, and in three of those four (Items A, B, and C) they fall further after arrival.

A large decline is consistent with buyers who, before the announcement, did not expect new units of the item in the near term and paid accordingly. Item D, by contrast, already traded close to its retail price before the announcement once its unit counts are corrected by hand, so it had little premium to lose (Section 4.3). These are readings of the pattern, not tests of it.

Both the timing of the announcement and the selling format are choices the manufacturer makes, which leads to the questions in Section 5.5.

### 5.3 Methodological Contribution

We use a **two-pass LLM procedure** for bundle-sale detection and per-unit price reconstruction in C2C marketplace transaction data. The key design choice, separating purity classification (dual-image call) from quantity counting (single-image call), resolves a recurring failure mode in single-pass vision-language model inference that our prompt revisions did not fix, in which the presence of the reference image led the model to overcount units at temperature = 0. In two hand-checked random samples of 11 listings each, the pipeline classified 11 of 11 and 10 of 11 correctly, with no false positives, and the earlier quantity errors did not recur. A later hand check of every retained listing of one item showed that the model we used miscounts lots of six or more units (Section 3.5.4), so counts for large lots need to be verified by hand. The general methodology, in which a VLM checks each listing against a reference SKU image, can be applied, with that caveat, to other studies that rely on C2C or B2C listing data, whether collected directly from platforms or through aggregators such as aucfan. In such data bundle listings are common, and titles alone often do not identify them.

### 5.4 Limitations

The present study carries several important limitations. The most fundamental is the absence of an untreated comparison group: the design is a single-group event study that compares each item's prices before and after its own re-release. Without comparison items that were not re-released, the estimates cannot rule out concurrent trends, such as a gradual decline in an IP's popularity, that would have lowered prices regardless of the supply event (Miller 2023). Relatedly, while the timing of each re-release is set by the manufacturer, the decision to re-release a given item may respond to accumulated demand, so the selected items are not a random sample of collectibles. Beyond identification, the pre-event baseline combines Phase 1 and Phase 2 observations for every item (Phase 2 only for Item F), so no item has a baseline made only of pre-announcement prices. The measured Phase 3 erosion is benchmarked against an already partially adjusted reference, likely understating the full decline. In Item D the miscounts were confined to lots that the model counted as six or more units, so for the other items unit counts were checked by hand only in random samples and for the two such lots in Item E (Section 3.5.4). Finally, the small sample (six items), mixed censoring status (two right-censored items), and low Phase 3 transaction counts for most items (median $n_{\text{Phase 3 txns}} = 7$, excluding Item C's 207) limit the statistical power available for cross-sectional hypothesis testing. All quantitative findings should be read as indicative rather than definitive.

### 5.5 Directions for Future Research

Four extensions merit priority. The most direct improvement to identification is a difference-in-differences design: pairing each re-released item with comparable items from the same IP and product format that were not re-released during the window would separate the supply-shock effect from IP-level demand trends (for examples of such comparison designs, see Che et al. 2023, Williams et al. 2024). Beyond this, replication with a larger sample, ideally balanced across release types (direct sale versus random draw), price tiers, and IP categories, would increase the statistical power available for cross-sectional analyses. Whether announcement lead time is related to the size of the Phase 3 decline cannot be judged from six items and could be tested with a larger sample. Extending post-T2 observation windows beyond 120 days would test whether scarcity premiums eventually recover as re-released inventory is absorbed by collectors and resold units reenter the secondary market, a question that bears on how long the effect of a re-release lasts. Finally, applying the two-date framework to items for which the re-release is subsequently *canceled* would separate the announcement component of the supply shock from the realization component, giving a cleaner view of the information channel than the current design permits.

The selling format raises a further question. If a random draw sets no ceiling on the resale price of a single item (Section 4.7), does re-releasing an item through a random draw hold up the resale price of its most sought-after design, where a direct re-release would pull that price back toward retail? If it does, a manufacturer that can re-release an item either way faces a choice, and which format it should use becomes a question of its own. The pricing and design of random-draw selling has been studied in operations management (Chen et al. 2021), and existing theory on blind boxes sold alongside a secondary market takes the blind-box format as given and does not consider re-releases (Feng et al. 2026).

In sum, this paper measures how resale prices move when a manufacturer re-releases a discontinued item. Two features of a re-release are in the manufacturer's hands: when the news is released relative to delivery, and the format in which the units are sold. How a manufacturer should make these two choices is the question that this evidence raises and that a larger study could address.

## Appendix A: Individual Item Price Trajectories

The following panels provide high-resolution, per-item price trajectory charts. Each panel includes: scatter points (filled = reliable days with n ≥ 3 transactions; hollow = sparse days with n < 3), a 7-point rolling median trend line, T1/T2 event markers, and phase shading.

**Figure A-A: Item A, Posable Figure**
![Item A](figures/fig_asset_a.png)

**Figure A-B: Item B, Acrylic Stand** *(right-censored at τ = +50)*
![Item B](figures/fig_asset_b.png)

**Figure A-C: Item C, Plush Mascot** *(T1 eight days before T2)*
![Item C](figures/fig_asset_c.png)

**Figure A-D: Item D, Holographic Badge** *(drawn from the pipeline's unit counts; the high point annotated at τ = −100 is a miscounted lot, see Section 3.5.4)*
![Item D](figures/fig_asset_d.png)

**Figure A-E: Item E, Blind-Box Badge**
![Item E](figures/fig_asset_e.png)

**Figure A-F: Item F, Lottery Plush** *(right-censored at τ = +71; pre-T2 extends to τ = −287)*
![Item F](figures/fig_asset_f.png)

## References

Boyacı T, Özer Ö (2010) Information acquisition for capacity planning via pricing and advance selling: When to stop and act? *Oper. Res.* 58(5):1328–1349.

Bulow JI (1982) Durable-goods monopolists. *J. Political Econom.* 90(2):314–332.

Che X, Katayama H, Lee P (2023) Product-harm crises and spillover effects: A case study of the Volkswagen diesel emissions scandal in eBay used car auction markets. *J. Marketing Res.* 60(2):409–424.

Chen N, Elmachtoub AN, Hamilton ML, Lei X (2021) Loot box pricing and design. *Management Sci.* 67(8):4809–4825.

Chevalier JA, Goolsbee A (2009) Are durable goods consumers forward-looking? Evidence from college textbooks. *Quart. J. Econom.* 124(4):1853–1884.

Coase RH (1972) Durability and monopoly. *J. Law Econom.* 15(1):143–149.

Cui Y, Duenyas I, Şahin Ö (2014) Should event organizers prevent resale of tickets? *Management Sci.* 60(9):2160–2179.

Einav L, Farronato C, Levin J (2016) Peer-to-peer markets. *Annual Rev. Econom.* 8(1):615–635.

Fay S, Xie J (2008) Probabilistic goods: A creative way of selling products and services. *Marketing Sci.* 27(4):674–690.

Feng Y, Sun C, Yang C (2026) The impact of secondary markets on selling blind boxes with set bonuses. Working paper, Shanghai University of Finance and Economics, Shanghai. https://ssrn.com/abstract=4284733

Hendricks KB, Singhal VR (2003) The effect of supply chain glitches on shareholder wealth. *J. Oper. Management* 21(5):501–522.

Ludwig J, Mullainathan S, Rambachan A (2026) Large language models: An applied econometric framework. *Annual Rev. Econom.* 18(1):283–316.

MacKinlay AC (1997) Event studies in economics and finance. *J. Econom. Literature* 35(1):13–39.

Miller DL (2023) An introductory guide to event study models. *J. Econom. Perspect.* 37(2):203–230.

Steele D, Emadi SM, Kesavan S (2025) Intertemporal pricing with resellers: An empirical study of product drops. *Management Sci.* 71(9):7263–7285.

Stock A, Balachander S (2005) The making of a "hot product": A signaling explanation of marketers' scarcity strategy. *Management Sci.* 51(8):1181–1192.

Su X (2010) Optimal pricing with speculators and strategic consumers. *Management Sci.* 56(1):25–40.

Waldman M (2003) Durable goods theory for real world markets. *J. Econom. Perspect.* 17(1):131–154.

Williams CJM, Reddig K, Nowak A (2024) Collectible pricing and collector utility: The role of production commitments. Working paper, West Virginia University, Morgantown.

---

*Transaction records were exported from aucfan. Item names are withheld, and no information about individual buyers or sellers is reported.*
