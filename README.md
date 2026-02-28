# Slot Mechanics Taxonomy

A structured reference for slot game mechanics, covering database schema design, Return to Player (RTP) modeling, and volatility classification.

---

## Table of Contents

1. [Overview](#overview)
2. [Database Schema](#database-schema)
   - [Mechanics Table](#mechanics-table)
   - [Reel Configurations Table](#reel-configurations-table)
   - [Paylines Table](#paylines-table)
   - [Symbols Table](#symbols-table)
   - [Bonus Features Table](#bonus-features-table)
   - [RTP Profiles Table](#rtp-profiles-table)
   - [Volatility Profiles Table](#volatility-profiles-table)
   - [Entity Relationship Summary](#entity-relationship-summary)
3. [RTP Modeling](#rtp-modeling)
   - [Core Formula](#core-formula)
   - [Base Game RTP](#base-game-rtp)
   - [Bonus Contribution RTP](#bonus-contribution-rtp)
   - [Weighted RTP Across Pay Tables](#weighted-rtp-across-pay-tables)
   - [RTP Verification](#rtp-verification)
4. [Volatility Classification](#volatility-classification)
   - [Classification Tiers](#classification-tiers)
   - [Key Metrics](#key-metrics)
   - [Classification Algorithm](#classification-algorithm)
   - [Composite Score Formula](#composite-score-formula)
5. [Mechanic Categories](#mechanic-categories)
6. [Usage Examples](#usage-examples)
7. [Glossary](#glossary)

---

## Overview

This taxonomy defines a consistent vocabulary and data model for describing slot game mechanics. It enables:

- Systematic cataloguing of reel mechanics, bonus features, and pay structures
- Reproducible RTP calculations and audit trails
- Standardised volatility scoring for game comparison and regulatory reporting

---

## Database Schema

### Mechanics Table

The central table that anchors every slot game or mechanic variant.

```sql
CREATE TABLE mechanics (
    mechanic_id       SERIAL PRIMARY KEY,
    name              VARCHAR(120)  NOT NULL,
    category          VARCHAR(60)   NOT NULL,  -- see Mechanic Categories
    reel_config_id    INTEGER       REFERENCES reel_configurations(reel_config_id),
    payline_id        INTEGER       REFERENCES paylines(payline_id),
    rtp_profile_id    INTEGER       REFERENCES rtp_profiles(rtp_profile_id),
    volatility_id     INTEGER       REFERENCES volatility_profiles(volatility_id),
    description       TEXT,
    release_year      SMALLINT,
    created_at        TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);
```

| Column | Type | Description |
|---|---|---|
| `mechanic_id` | SERIAL PK | Unique identifier |
| `name` | VARCHAR(120) | Human-readable mechanic name |
| `category` | VARCHAR(60) | Top-level mechanic category (see [Mechanic Categories](#mechanic-categories)) |
| `reel_config_id` | FK | Linked reel layout |
| `payline_id` | FK | Linked payline structure |
| `rtp_profile_id` | FK | Linked RTP model |
| `volatility_id` | FK | Linked volatility profile |

---

### Reel Configurations Table

Describes the physical or virtual reel layout.

```sql
CREATE TABLE reel_configurations (
    reel_config_id    SERIAL PRIMARY KEY,
    layout_name       VARCHAR(60)  NOT NULL,  -- e.g. "5x3", "6x4", "Megaways"
    reel_count        SMALLINT     NOT NULL CHECK (reel_count BETWEEN 1 AND 12),
    row_count         SMALLINT,               -- NULL for variable-row formats
    max_rows          SMALLINT,               -- max rows for variable formats
    min_rows          SMALLINT,               -- min rows for variable formats
    reel_type         VARCHAR(30)  NOT NULL,  -- "standard" | "cascade" | "megaways" | "infinity"
    notes             TEXT
);
```

**Reel Type Values**

| Value | Description |
|---|---|
| `standard` | Fixed rows and reels |
| `cascade` | Winning symbols removed; remaining symbols fall |
| `megaways` | Variable rows per reel on each spin |
| `infinity` | Expanding reel mechanic with no fixed upper boundary |

---

### Paylines Table

Captures the payline or cluster-pay structure.

```sql
CREATE TABLE paylines (
    payline_id        SERIAL PRIMARY KEY,
    pay_type          VARCHAR(30)  NOT NULL,  -- "fixed" | "adjustable" | "ways" | "cluster" | "both-ways"
    line_count        INTEGER,               -- NULL for ways/cluster
    ways_count        INTEGER,               -- e.g. 243, 1024, 117649 (Megaways max)
    direction         VARCHAR(20)  NOT NULL DEFAULT 'left-to-right',
    notes             TEXT
);
```

**Pay Type Values**

| Value | Description |
|---|---|
| `fixed` | Set number of paylines always active |
| `adjustable` | Player selects number of active paylines |
| `ways` | All adjacent symbol combinations pay |
| `cluster` | Groups of adjacent matching symbols pay |
| `both-ways` | Wins count left-to-right and right-to-left |

---

### Symbols Table

Defines every symbol type used by a mechanic.

```sql
CREATE TABLE symbols (
    symbol_id         SERIAL PRIMARY KEY,
    mechanic_id       INTEGER      NOT NULL REFERENCES mechanics(mechanic_id),
    symbol_name       VARCHAR(60)  NOT NULL,
    symbol_type       VARCHAR(30)  NOT NULL,  -- "standard" | "wild" | "scatter" | "bonus" | "multiplier"
    is_stacked        BOOLEAN      NOT NULL DEFAULT FALSE,
    is_expanding      BOOLEAN      NOT NULL DEFAULT FALSE,
    multiplier_value  NUMERIC(8,2),           -- NULL unless symbol_type = 'multiplier'
    paytable          JSONB                   -- { "3of": 5, "4of": 20, "5of": 100 }
);
```

**Symbol Type Values**

| Value | Description |
|---|---|
| `standard` | Regular paying symbol |
| `wild` | Substitutes for standard symbols |
| `scatter` | Pays regardless of position; often triggers bonus |
| `bonus` | Triggers a bonus game or feature |
| `multiplier` | Applies a win multiplier |

---

### Bonus Features Table

Catalogues optional or triggered features attached to a mechanic.

```sql
CREATE TABLE bonus_features (
    feature_id        SERIAL PRIMARY KEY,
    mechanic_id       INTEGER      NOT NULL REFERENCES mechanics(mechanic_id),
    feature_name      VARCHAR(90)  NOT NULL,
    feature_type      VARCHAR(40)  NOT NULL,  -- see Feature Type Values
    trigger_type      VARCHAR(30)  NOT NULL,  -- "scatter" | "bonus-symbol" | "random" | "buy-in"
    min_trigger_count SMALLINT,
    avg_frequency     NUMERIC(10,4),          -- average spins between triggers
    rtp_contribution  NUMERIC(6,4),           -- proportion of total RTP (0–1)
    notes             TEXT
);
```

**Feature Type Values**

| Value | Description |
|---|---|
| `free-spins` | Award rounds with no additional wager |
| `pick-bonus` | Player selects items to reveal prizes |
| `wheel` | Spin a prize wheel |
| `hold-and-spin` | Hold winning positions; re-spin remaining |
| `jackpot` | Fixed or progressive top prize |
| `gamble` | Optional double-or-nothing round |
| `buy-feature` | Player pays to enter bonus directly |

---

### RTP Profiles Table

Stores the computed or certified RTP breakdown for a mechanic.

```sql
CREATE TABLE rtp_profiles (
    rtp_profile_id    SERIAL PRIMARY KEY,
    mechanic_id       INTEGER      REFERENCES mechanics(mechanic_id),
    target_rtp        NUMERIC(7,4) NOT NULL,  -- e.g. 96.2100 (%)
    base_game_rtp     NUMERIC(7,4) NOT NULL,
    bonus_rtp         NUMERIC(7,4) NOT NULL DEFAULT 0,
    jackpot_rtp       NUMERIC(7,4) NOT NULL DEFAULT 0,
    certified_rtp     NUMERIC(7,4),           -- regulator-verified value
    simulation_rounds BIGINT,                 -- number of rounds used in Monte Carlo sim
    confidence_level  NUMERIC(5,2),           -- e.g. 99.00 (%)
    certified_by      VARCHAR(80),
    certified_date    DATE,
    CONSTRAINT rtp_sums_to_target CHECK (
        ABS((base_game_rtp + bonus_rtp + jackpot_rtp) - target_rtp) < 0.01
    )
);
```

---

### Volatility Profiles Table

Stores scored volatility metrics for each mechanic.

```sql
CREATE TABLE volatility_profiles (
    volatility_id       SERIAL PRIMARY KEY,
    mechanic_id         INTEGER      REFERENCES mechanics(mechanic_id),
    volatility_tier     VARCHAR(20)  NOT NULL,  -- "low" | "medium-low" | "medium" | "medium-high" | "high" | "very-high"
    composite_score     NUMERIC(5,2) NOT NULL,  -- 0–100
    hit_frequency       NUMERIC(6,4) NOT NULL,  -- winning rounds / total rounds (0–1)
    max_win_multiplier  INTEGER      NOT NULL,  -- max payout as multiple of total bet
    avg_win_multiplier  NUMERIC(8,2) NOT NULL,
    variance            NUMERIC(12,4),          -- statistical variance of win distribution
    std_deviation       NUMERIC(10,4),
    session_bankroll_x  SMALLINT,               -- recommended bankroll in bet multiples
    notes               TEXT
);
```

---

### Entity Relationship Summary

```
mechanics
   ├── reel_configurations   (1 mechanic → 1 reel config)
   ├── paylines              (1 mechanic → 1 payline structure)
   ├── symbols               (1 mechanic → many symbols)
   ├── bonus_features        (1 mechanic → many features)
   ├── rtp_profiles          (1 mechanic → 1 RTP profile)
   └── volatility_profiles   (1 mechanic → 1 volatility profile)
```

---

## RTP Modeling

Return to Player (RTP) is the long-run percentage of wagered money returned to players. All RTP values in this schema are expressed as a percentage of total bet (e.g., `96.50` means 96.50 %).

### Core Formula

```
RTP (%) = (Total Expected Return / Total Expected Wager) × 100
```

### Base Game RTP

The base game RTP accounts for all wins occurring outside of bonus features.

```
BaseGameRTP = Σ (symbol_combination_probability × payout_multiplier) × 100
```

For a standard 5-reel, 3-row, 20-payline game:

```
BaseGameRTP = Σ_{s ∈ Symbols} Σ_{n=3}^{5} [ P(n-of-s) × Pay(n-of-s) × lines ] / bet_per_spin × 100
```

Where:
- `P(n-of-s)` = probability of landing `n` of symbol `s` on a payline
- `Pay(n-of-s)` = payout for that combination in coins
- `lines` = active payline count

### Bonus Contribution RTP

```
BonusRTP = P(trigger) × E[BonusPayout]
```

Where:
- `P(trigger)` = probability of triggering the bonus per spin (1 / avg_frequency)
- `E[BonusPayout]` = expected payout per bonus occurrence (in bet multiples)

### Weighted RTP Across Pay Tables

When a mechanic supports multiple bet levels or pay tables, the effective RTP is:

```
EffectiveRTP = Σ_{t ∈ PayTables} [ Weight(t) × RTP(t) ]
```

Where `Weight(t)` is the proportion of rounds played at pay table `t`.

### RTP Verification

All RTP profiles should be validated against a Monte Carlo simulation.

Recommended simulation parameters:

| Parameter | Minimum | Recommended |
|---|---|---|
| Simulation rounds | 10,000,000 | 1,000,000,000 |
| Confidence level | 95 % | 99 % |
| Tolerance band | ± 0.10 % | ± 0.05 % |

The `simulation_rounds` and `confidence_level` columns in `rtp_profiles` store these parameters for audit purposes.

---

## Volatility Classification

Volatility (also called variance) describes the risk profile of a slot — how frequently wins occur and how large those wins tend to be relative to the stake.

### Classification Tiers

| Tier | `volatility_tier` Value | Composite Score Range |
|---|---|---|
| Low | `low` | 0 – 20 |
| Medium-Low | `medium-low` | 21 – 35 |
| Medium | `medium` | 36 – 55 |
| Medium-High | `medium-high` | 56 – 70 |
| High | `high` | 71 – 85 |
| Very High | `very-high` | 86 – 100 |

### Key Metrics

| Metric | Column | Description |
|---|---|---|
| Hit Frequency | `hit_frequency` | Fraction of spins that return any win. Range: 0–1. |
| Max Win Multiplier | `max_win_multiplier` | Highest possible win as a multiple of total bet. |
| Average Win Multiplier | `avg_win_multiplier` | Mean win size on a winning spin (bet multiples). |
| Variance | `variance` | Statistical variance of the win distribution. |
| Standard Deviation | `std_deviation` | Square root of variance; same unit as win multipliers. |
| Session Bankroll | `session_bankroll_x` | Recommended bankroll in bet multiples for a 200-spin session. |

### Classification Algorithm

The composite volatility score is calculated from normalised sub-scores for each key metric.

**Step 1 – Normalise each metric to a 0–100 sub-score**

| Metric | Low Score (→ 0) | High Score (→ 100) | Formula |
|---|---|---|---|
| Hit Frequency | 0.45+ (very frequent) | 0.10 or less (rare) | `clamp((0.45 − hit_freq) / 0.35 × 100, 0, 100)` — values above 0.45 clamp to 0 |
| Max Win Multiplier | 1× | ≥ 25,000× (valid range: ≥ 1) | `clamp(log10(max_win) / log10(25000) × 100, 0, 100)` |
| Std Deviation | < 5 | ≥ 200 | `clamp(log10(std_dev + 1) / log10(201) × 100, 0, 100)` |

**Step 2 – Apply weights**

| Metric | Weight |
|---|---|
| Hit Frequency | 40 % |
| Max Win Multiplier | 35 % |
| Std Deviation | 25 % |

### Composite Score Formula

```
CompositeScore = (HitFreqScore × 0.40)
              + (MaxWinScore  × 0.35)
              + (StdDevScore  × 0.25)
```

**Example — High-Volatility Mechanic**

| Metric | Value | Sub-Score |
|---|---|---|
| Hit Frequency | 0.18 | `clamp((0.45 − 0.18) / 0.35 × 100, 0, 100) = 77.1` |
| Max Win Multiplier | 10,000× | `clamp(log10(10000) / log10(25000) × 100, 0, 100) = 90.9` |
| Std Deviation | 85 | `clamp(log10(86) / log10(201) × 100, 0, 100) = 84.0` |
| **Composite Score** | | `77.1×0.40 + 90.9×0.35 + 84.0×0.25 = **83.7 → High**` |

---

## Mechanic Categories

The `category` column in `mechanics` uses the following controlled vocabulary:

| Category | Description |
|---|---|
| `base-game` | Standard spinning mechanic with no special engine |
| `megaways` | BTG-licensed variable-rows-per-reel engine |
| `cluster-pays` | Adjacent-symbol cluster wins, no fixed paylines |
| `cascading-reels` | Winning symbols removed; new symbols fill gaps |
| `hold-and-spin` | Partial reel lock with re-spin rounds |
| `tumble` | Synonym for cascading-reels (provider-specific) |
| `expanding-reels` | Reels grow in height during the feature |
| `linked-jackpot` | Game connected to a shared jackpot pool |
| `buy-feature` | Direct purchase path into bonus round |
| `hybrid` | Combines two or more primary categories |

---

## Usage Examples

### Insert a New Mechanic

```sql
-- 1. Reel configuration
INSERT INTO reel_configurations (layout_name, reel_count, row_count, reel_type)
VALUES ('5x3', 5, 3, 'standard')
RETURNING reel_config_id;  -- assume returns 1

-- 2. Payline structure
INSERT INTO paylines (pay_type, line_count, direction)
VALUES ('fixed', 20, 'left-to-right')
RETURNING payline_id;  -- assume returns 1

-- 3. RTP profile
INSERT INTO rtp_profiles (target_rtp, base_game_rtp, bonus_rtp, simulation_rounds, confidence_level)
VALUES (96.20, 72.40, 23.80, 1000000000, 99.00)
RETURNING rtp_profile_id;  -- assume returns 1

-- 4. Volatility profile
INSERT INTO volatility_profiles (
    volatility_tier, composite_score, hit_frequency,
    max_win_multiplier, avg_win_multiplier, std_deviation, session_bankroll_x
)
VALUES ('high', 78.50, 0.22, 5000, 3.40, 62.10, 150)
RETURNING volatility_id;  -- assume returns 1

-- 5. Mechanic record
INSERT INTO mechanics (name, category, reel_config_id, payline_id, rtp_profile_id, volatility_id)
VALUES ('Phoenix Cascade', 'cascading-reels', 1, 1, 1, 1);
```

### Query All High-Volatility Mechanics Above 96 % RTP

```sql
SELECT
    m.name,
    m.category,
    r.target_rtp,
    v.volatility_tier,
    v.composite_score,
    v.hit_frequency,
    v.max_win_multiplier
FROM mechanics m
JOIN rtp_profiles       r ON r.rtp_profile_id  = m.rtp_profile_id
JOIN volatility_profiles v ON v.volatility_id   = m.volatility_id
WHERE r.target_rtp    >= 96.00
  AND v.volatility_tier IN ('high', 'very-high')
ORDER BY v.composite_score DESC;
```

---

## Glossary

| Term | Definition |
|---|---|
| **RTP** | Return to Player — the theoretical percentage of wagered money returned over a large number of spins. |
| **Volatility** | A measure of risk: how often and how much a slot pays relative to the stake. |
| **Hit Frequency** | The proportion of spins that result in any win. |
| **Max Win Multiplier** | The highest achievable single-spin payout expressed as a multiple of the total bet. |
| **Payline** | A line across the reels along which matching symbols are evaluated for a win. |
| **Scatter** | A symbol that pays or triggers features regardless of its position on the reels. |
| **Wild** | A symbol that substitutes for standard symbols to complete winning combinations. |
| **Megaways** | A mechanic with a variable number of rows per reel, producing thousands of ways to win. |
| **Cascading Reels** | A mechanic where winning symbols are removed and replaced by new ones, enabling chain wins. |
| **Monte Carlo Simulation** | A statistical method using repeated random sampling to estimate RTP and variance. |
| **Composite Score** | A weighted 0–100 score summarising overall volatility from multiple metrics. |
