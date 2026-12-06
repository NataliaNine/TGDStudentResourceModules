# Institutional Signaling of Support and Inclusion for TGD Students

An interdisciplinary computer science and critical transgender studies capstone project evaluating how well public Carnegie R1 universities back up the welcoming "front-door" signaling of their online admissions portals with documented on-campus infrastructure for transgender and gender diverse (TGD) students.

------------------------------------------------------------------------

## Project Overview

With the Campus Pride Index offline since late 2024, prospective TGD college students lack a centralized, up-to-date resource to compare institutional support before committing to a university. This project addresses that gap across three integrated deliverables:

1.  **Reusable Evaluation Matrix & Scoring Rubric:** A structured content-review framework grounded in national best-practice guidelines from the Consortium of Higher Education LGBT Resource Professionals, evaluating institutions across four core domains:
    - **Admissions Interfaces:** Common App and institution-specific direct application portals (chosen/preferred name, gender identity, and pronoun collection).
    - **Identity Management:** Self-service web controls for chosen names, pronouns, and gender markers across campus IT systems, ID cards, and learning management platforms.
    - **Campus Resources:** Dedicated LGBTQ+/TGD resource centers, staffing, peer programming, and campus-wide training/visibility.
    - **Housing, Facilities & Healthcare:** Gender-inclusive housing options, accessible all-gender restrooms, and gender-affirming student health services/insurance coverage.
2.  **Empirical Content Audit (Great Lakes Public R1 Sample):** Application of the rubric to eight public Carnegie R1 universities across four Great Lakes states spanning neutral to strongly positive Movement Advancement Project (MAP) Gender Identity policy tiers (**Illinois, Michigan, Pennsylvania, and Wisconsin**), combining public web content capture with grounded AI-assisted verification.
3.  **Interactive R/Plotly Infographic Prototype:** A modular, data-driven HTML dashboard built in R Markdown (`rmarkdown`, `tidyverse`, `sf`, `tigris`, and `plotly`) designed to serve as the visualization engine for a modern Campus Pride Index replacement platform.

------------------------------------------------------------------------

## Repository & File Structure

``` text
├── Dashboard.Rmd                                   # Main R Markdown dashboard & visualization source
├── Dashboard.html                                  # Knitted standalone interactive HTML prototype
├── Filtered School Data - 4 Category.csv           # Primary empirical dataset (8 Great Lakes R1 schools)
├── Filtered School Data - Dummy Data.csv           # Extended national/regional demo dataset
├── Filtered School Data - Dummy Data - Cities.csv  # Metro-level demo dataset for city zoom maps
└── README.md                                       # Project & schema documentation
```

------------------------------------------------------------------------

## Visualization Modules

The R Markdown dashboard generates up to four interactive modules depending on the active dataset mode:

1.  **Regional Policy & Institutional Score Map (`{r map}`):**
    - Choropleth map of target Great Lakes states shaded by **MAP Gender Identity Policy Score** tiers (`High`, `Medium`, `Fair`, `Low`, and `Negative`).
    - Institution markers colored along a continuous `0%–100%` gradient by **Overall Campus Score** (or **Identity Management Score** if `Campus Pct` is omitted), with custom label nudging and rich mouse-over breakdown tooltips.
2.  **Metro Area Zoom Maps (`{r city_map}` — Demo Mode):**
    - Automatically crops US Census TIGER/Line county boundaries, waterways (`area_water`), and primary/secondary road networks (`roads`) around metropolitan clusters (Chicago, Cleveland, Milwaukee, Cincinnati) using a configurable mile radius (`buffer_miles`).
    - Aggregates co-located city hub markers (`unitid == "000000"`) with dynamic bulleted school lists on hover.
3.  **Institutional Score Breakdown by Category (`{r category_cluster_bar}`):**
    - Horizontal clustered bar chart comparing up to six metrics per school (`Common App`, `Admissions (Direct)`, `Identity Management`, `Campus Resources`, `Housing & Facilities`, and `Overall Campus Score`).
    - Features state-policy-tinted background bands behind each institution cluster and an auto-scaling container height based on active institution and category counts.
4.  **Score Delta Dumbbell Chart (`{r score_delta_dumbbell}`):**
    - Compares front-door application scores (`Own Interface App Score` and `Common App Score`) directly against `Campus Experience Score`, sorted descending by overall campus performance.
    - Uses non-overlapping dynamic label placement (`left`, `top`, `right`) and unified institution-level hover cards.

------------------------------------------------------------------------

## Input CSV Schema & Data Format

The `load_dataset()` function uses a **single-pass schema-aware parser** that dynamically detects available scoring columns and builds hover tooltips automatically.

### 1. Special Sentinel Rows (Required)

Every CSV dataset **must** include two metadata rows identified by the `School Name` column before the institution records:

| `School Name` | Purpose | Required Fields |
|:-----------------------|:-----------------------|:-----------------------|
| **`MAX_SCORES`** | Defines the maximum possible point denominator for each rubric domain (used to compute baseline percentages). | Numeric maximums in `Admissions` (and any category point columns). |
| **`Common App`** | Sets the standardized baseline score applied to every institution where `common_app == "Yes"`. | Numeric score in `Admissions` and formatted percentage in `Admissions Pct` (e.g., `72.22%`). |

### 2. Institution Columns Reference

| Column Name | Type | Required | Description & Formatting Rules |
|:-----------------|:-----------------|:-----------------|:-----------------|
| `unitid` | String / Int | **Yes** | 6-digit IPEDS Unit ID (automatically zero-padded). Use `000000` to designate a multi-school city aggregation marker on the regional map. |
| `School Name` | String | **Yes** | Full official institution name (displayed in hover tooltips). |
| `School Name Short` | String | **Yes** | Abbreviated institution name (used for map annotations and y-axis labels). |
| `city` | String | **Yes** | City name (used for tooltips and metro-map bounding box filtering). |
| `state` | String | **Yes** | Full US state name (e.g., `"Michigan"`, `"Wisconsin"`), matched against US Census state boundaries and MAP policy scores. |
| `Latitude` | Float | **Yes** | Institution latitude in decimal degrees (WGS84 / NAD83). |
| `Longitude` | Float | **Yes** | Institution longitude in decimal degrees (negative for Western Hemisphere). |
| `common_app` | String | **Yes** | `"Yes"` or `"No"` indicating whether the institution accepts the Common App. |
| `Direct App Allowed` | String | **Yes** | `"Yes"` or `"No"` indicating whether an institution-specific admissions portal was evaluated. |
| `Admissions` | Float | Conditional | Raw points earned on the institution's direct admissions interface (`NA` if `Direct App Allowed == "No"`). |
| `Admissions Pct` | String / Float | Conditional | Percentage score for direct admissions (e.g., `"61.11%"`). |
| `Identity` | Float | **Yes** | Raw points earned in the **Identity Management** domain. |
| `Identity Pct` | String / Float | **Yes** | Percentage score for **Identity Management** (fallback color metric if `Campus Pct` is absent). |
| `Resources` | Float | Optional | Raw points earned in the **Campus Resources** domain. |
| `Resources Pct` | String / Float | Optional | Percentage score for **Campus Resources**. |
| `Housing and Facilities` | Float | Optional | Raw points earned in the **Housing & Facilities** domain. |
| `Housing and Facilities Pct` | String / Float | Optional | Percentage score for **Housing & Facilities**. |
| `Campus` | Float | Optional | Composite raw points earned across all on-campus domains. |
| `Campus Pct` | String / Float | Optional | Composite **Overall Campus Score (%)** used for map marker coloring, bar chart totals, and dumbbell comparisons. |
| `State MAP GI Score` | Float | **Yes** | Movement Advancement Project (MAP) Gender Identity policy tally for the state. |
| `State MAP SO Score` | Float | **Yes** | Movement Advancement Project (MAP) Sexual Orientation policy tally for the state. |
| `nudge_x` | Float | Optional | Horizontal pixel offset (`xshift`) for regional map labels (`> 0` shifts right, `< 0` shifts left, `0` centers). |
| `nudge_y` | Float | Optional | Vertical pixel offset (`yshift`) for regional map labels (`> 0` shifts up, `< 0` shifts down). |
| `city_nudge_x` | Float | Optional | Optional override for horizontal pixel label offset in metro zoom maps (falls back to `nudge_x`). |
| `city_nudge_y` | Float | Optional | Optional override for vertical pixel label offset in metro zoom maps (falls back to `nudge_y`). |

------------------------------------------------------------------------

## How to Customize & Manipulate the Output

### 1. Switching Between Empirical Data and Multi-City Demo Mode

In the `{r data}` setup chunk, toggle `use_real_data`:

``` r
use_real_data <- TRUE   # Loads "Filtered School Data - 4 Category.csv" (8 R1 institutions)
use_real_data <- FALSE  # Loads national/regional demo CSVs and renders the 4 metro zoom maps
```

### 2. Adding New Institutions or States

1.  **Append a row** to your target CSV with the institution's IPEDS `unitid`, coordinates, MAP scores, and rubric scores.
2.  **State Map Coverage:** `target_states` is automatically derived from `unique(schools$state)` plus `extra_state_scores` (`Indiana` and `Ohio` are included by default to fill the Great Lakes regional frame). To add states outside the Great Lakes, simply include their rows in the CSV; `tigris::states()` and `tigris::counties()` will fetch their Census shapefiles automatically.
3.  **Prevent Label Collisions on Maps:** Adjust `nudge_x` and `nudge_y` (in screen pixels) directly in the CSV for any nearby institutions. Positive `nudge_x` automatically sets `xanchor = "left"`, and negative `nudge_x` sets `xanchor = "right"`.

### 3. Adding or Removing Metro Zoom Maps

In demo mode (`use_real_data <- FALSE`), call `build_city_map()` inside a chunk with `results='asis'`:

``` r
build_city_map(
  target_city  = "Chicago",  # Must match values in the CSV `city` column
  buffer_miles = 3,          # Bounding box radius around metro institutions
  width        = 650,        # Widget width in pixels
  height       = 650         # Widget height in pixels
)
```

### 4. Adjusting Chart Layout, Spacing & Colors

- **Color Palette:**
  - Regional & city map score gradients are controlled by `pastel_rainbow_colors` in `{r data}`.
  - Bar chart category colors are mapped in `cat_colors` inside `{r category_cluster_bar}`.
  - Dumbbell chart domain colors are mapped in `dumbbell_colors` inside `{r score_delta_dumbbell}`.
  - State policy choropleth fills and translucent row bands are controlled by `scale_fill_manual()` (`{r map}`) and `map_tier_rgba` (`{r category_cluster_bar}`).
- **Header & Legend Spacing:**
  - In `{r category_cluster_bar}`, `top_margin_px` (`170`) controls the vertical space reserved above the plot area for the title and 2-row (`3 × 2`) horizontal legend (`entrywidth = 0.29`, `entrywidthmode = "fraction"`).
  - In `{r score_delta_dumbbell}`, `db_top_px` (`135`) controls the header-to-legend buffer, and `x_text` / `y_text_num` (`±1.1` horizontal data units, `+0.19` vertical row units) control the distance between numeric labels and data points.

------------------------------------------------------------------------

## Setup & Rendering Requirements

Install the required R packages before knitting `Dashboard.Rmd` to HTML:

``` r
install.packages(c("tidyverse", "sf", "tigris", "plotly", "rmarkdown", "bslib"))
```

- **Census Boundary Caching:** `options(tigris_use_cache = TRUE)` is enabled so US Census shapefiles are downloaded once and cached locally on subsequent renders.

- **Knitting:** Open `Dashboard.Rmd` in RStudio and click **Knit**, or run:

  ``` r
  rmarkdown::render("Dashboard.Rmd")
  ```
