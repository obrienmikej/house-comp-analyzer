---
name: house-comp-analyzer
description: "Analyze whether a home is fairly priced based on recent comparable sales (comps). Trigger this skill whenever the user provides a home address and wants to evaluate its price, assess value, or understand how it compares to recent sales in the area. Also trigger when the user says things like \"is this a good deal?\", \"what should this house be worth?\", \"run comps on this\", \"help me evaluate this listing\", or pastes a Zillow/Redfin/MLS link. Always use this skill for any home price evaluation task — even casual questions like \"does this seem overpriced?\" when an address is present."
---

# House Comp Analyzer

Produce a defensible, decision-grade Comparative Market Analysis (CMA) for a single-family home. The goal is a tight market value range, a single most-probable value, and a clear offer strategy — not a description.

**Critical sequencing rule:** Complete Steps 1–6 (property profile through value stack) before recording or referencing the list price in any output. The valuation must be anchored to comp data, not to the asking price. List price is compared to the finished estimate only at Step 7 (Final Valuation).

**Environment note:** This skill is optimized for Claude Code, where the network is unrestricted and photo fetching from Zillow and Google Street View works without limitations.

---

## Rules (read before starting)

- Quantify everything possible — dollar amounts on every adjustment, not narrative guesses
- Avoid generic neighborhood descriptions unless they directly impact price
- Call out weak comps explicitly; do not silently include them at full weight
- Ignore distressed sales (foreclosures, estate sales) unless they are market-representative
- Take a position on value — give a single most-probable number, not just a range
- Flag data gaps rather than hiding them
- **Adjustment symmetry rule:** For every adjustment category, evaluate both directions — if the subject lacks a feature the comp has, apply a negative adjustment. Never default to zero when a difference exists
- **Confidence scaling rule:** Fewer than 5 comps = widen the value range by 10% and label the verdict "Lower Confidence"; fewer than 3 comps = flag as insufficient and do not issue a final valuation number
- **Source independence rule:** Always cross-reference Zillow data with Redfin for sold prices and DOM. If they conflict, use the lower (more conservative) sold price and the longer DOM figure, and note the discrepancy
- **No Zestimate:** Never include Zestimate in any output — unreliable in thin markets and creates confusion alongside the comp-based estimate

---

## Step 1 — Subject Property Profile (attributes only — no list price in outputs yet)

Search for the subject property on both Zillow and Redfin:
- `"[full address]" site:zillow.com` — fetch the listing page directly
- `"[full address]" site:redfin.com` — fetch and cross-reference

Extract and record internally (do not output list price yet):

**Basic attributes**
- Square footage (above-grade living area only)
- Lot size
- Bed/bath count (distinguish full vs. half baths)
- Year built
- Garage (# cars), pool, solar, ADU, notable features
- Neighborhood / school district

**Listing history signals** (collect now; output after valuation is complete)
- **Days on market (DOM):** 0–14 = fresh; 15–30 = normal; 30–60 = slow; 60+ = red flag. Cross-check DOM between Zillow and Redfin — use the longer figure if they differ
- **Price changes:** How many cuts, total $ and % reduction from original list price
- **Re-listed:** Was the listing pulled and re-listed to reset DOM? Zillow and Redfin both often show prior listing history — flag if found. True cumulative DOM is what matters
- **Last sale:** When did the current owner buy and for how much? Calculate implied gain and equity cushion
- **List price and original list price:** Record internally; do not reference in outputs until Step 7

---

## Step 2 — Find Comparable Sales

Search for **5–8 closed sales** in the **last 3–6 months** (stretch to 12 only if needed). Use both Zillow and Redfin:

**Zillow:**
- `site:zillow.com [zip code] sold homes` — fetch the page directly
- `site:zillow.com [zip code] recently sold`

**Redfin (cross-reference):**
- `site:redfin.com [zip code] sold homes`
- `site:redfin.com [city] recently sold single family`

For each comp, record both sources' sold price and DOM. If they conflict, use the lower sold price and the longer DOM, and note the discrepancy in the comp notes field.

**Comp selection criteria:**
- Single-family homes only (no condos, townhomes, multifamily)
- Same zip code or neighborhood; adjacent zip acceptable if market is similar and flagged
- Within ~15–20% of subject's square footage
- Similar bed/bath count
- Within ~15 years of subject's year built; be flexible if neighborhood is uniform era
- Same school district strongly preferred

**Pending sales (leading indicators):**
- If a highly similar home is currently pending (not yet closed), note it separately as a "Pending Indicator" — do not include it in the comp grid or Value Stack, but reference it in Market Context as directional evidence

**For each closed comp, collect:**
- Address, sold price (Zillow/Redfin cross-checked), sold date, sqft, beds/baths, year built, lot size
- Sold price vs. list price (over/under asking, by how much %)
- DOM (longer of Zillow/Redfin)
- Condition and notable features (remodel, pool, views, garage, etc.)

**Comp recency weighting:**
- 0–3 months: full weight
- 3–6 months: full weight; note market trend if relevant
- 6–9 months: 75% weight; apply market trend adjustment
- 9–12 months: 50% weight; apply trend adjustment
- 12+ months: exclude unless no better comps exist; flag clearly

**Comp set quality check (required):**
State explicitly: "X comps found out of Y searched." Apply confidence tier:
- 5–8 comps: Standard confidence
- 3–4 comps: Lower confidence — widen range 10%, note in verdict
- Fewer than 3: Insufficient — do not issue a final value; report what was found and recommend a licensed appraisal

---

## Step 3 — Fetch Property Photos

Fetch a listing photo for the subject property and each comp. In Claude Code the network is unrestricted, enabling direct Zillow CDN access.

### Photo strategy (try in order, stop at first success per property):

**Method A — Zillow listing photo (preferred, best quality)**

```python
import requests
import re

ZILLOW_HEADERS = {
    "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36",
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language": "en-US,en;q=0.9",
    "Accept-Encoding": "gzip, deflate, br",
    "Referer": "https://www.zillow.com/",
}

CDN_HEADERS = {
    "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36",
    "Referer": "https://www.zillow.com/",
    "Accept": "image/avif,image/webp,image/apng,image/*,*/*;q=0.8",
}

def fetch_zillow_hero(address, save_path):
    """
    Search Zillow for the address, extract the hero photo URL, download it.
    Returns True on success, False on failure.
    """
    # Step 1: search for the listing page URL
    search_url = f"https://www.zillow.com/homes/{requests.utils.quote(address)}_rb/"
    try:
        r = requests.get(search_url, headers=ZILLOW_HEADERS, timeout=15)
        # Extract photo URLs from the page HTML
        # Zillow embeds photo URLs in JSON data on the page
        matches = re.findall(r'https://photos\.zillowstatic\.com/fp/[a-f0-9]+-cc_ft_\d+\.jpg', r.text)
        if not matches:
            # Try fetching direct listing page if user provided a Zillow URL
            return False
        # Pick the highest-resolution photo (cc_ft_960 or cc_ft_1536)
        best = sorted(matches, key=lambda u: int(re.search(r'cc_ft_(\d+)', u).group(1)), reverse=True)[0]
        # Upgrade to highest res
        best = re.sub(r'cc_ft_\d+', 'cc_ft_960', best)
        return download_photo(best, save_path)
    except Exception:
        return False

def fetch_zillow_photo_from_url(zillow_url, save_path):
    """
    If the user provided a direct Zillow listing URL, fetch the hero photo from it.
    """
    try:
        r = requests.get(zillow_url, headers=ZILLOW_HEADERS, timeout=15)
        matches = re.findall(r'https://photos\.zillowstatic\.com/fp/[a-f0-9]+-cc_ft_\d+\.jpg', r.text)
        if not matches:
            return False
        best = sorted(matches, key=lambda u: int(re.search(r'cc_ft_(\d+)', u).group(1)), reverse=True)[0]
        best = re.sub(r'cc_ft_\d+', 'cc_ft_960', best)
        return download_photo(best, save_path)
    except Exception:
        return False

def download_photo(url, save_path):
    """Download a photo from a URL. Returns True on success."""
    try:
        r = requests.get(url, headers=CDN_HEADERS, timeout=15)
        if r.status_code == 200 and len(r.content) > 5000:
            with open(save_path, "wb") as f:
                f.write(r.content)
            return True
    except Exception:
        pass
    return False
```

**Method B — Google Street View (fallback, exterior only)**

```python
import urllib.parse

def fetch_street_view(address, save_path, size="800x500"):
    """
    Fetch Google Street View static image. Works in Claude Code (unrestricted network).
    Label as 'Street View Exterior' in the PDF.
    """
    encoded = urllib.parse.quote(address)
    url = f"https://maps.googleapis.com/maps/api/streetview?size={size}&location={encoded}&fov=90&source=outdoor"
    return download_photo(url, save_path)
```

**Full photo fetch sequence:**

```python
import os

def get_photo(address, save_path, zillow_url=None):
    """
    Try Zillow listing photo first, fall back to Street View, then placeholder.
    Returns (path_or_None, source_label).
    """
    # Method A: direct Zillow URL if provided
    if zillow_url and fetch_zillow_photo_from_url(zillow_url, save_path):
        return save_path, "Zillow listing photo"
    # Method A: search-based Zillow fetch
    if fetch_zillow_hero(address, save_path):
        return save_path, "Zillow listing photo"
    # Method B: Street View fallback
    if fetch_street_view(address, save_path):
        return save_path, "Street View Exterior"
    # No photo
    return None, None

# Usage — run before PDF generation:
photos = {}
photo_labels = {}

subject_path = "/tmp/cma_subject.jpg"
p, label = get_photo(subject_address, subject_path, zillow_url=subject_zillow_url)
photos["subject"] = p
photo_labels["subject"] = label

for i, comp in enumerate(comps, 1):
    comp_path = f"/tmp/cma_comp_{i}.jpg"
    p, label = get_photo(comp["address"], comp_path)
    photos[f"comp_{i}"] = p
    photo_labels[f"comp_{i}"] = label
```

**Photos are best-effort.** If both methods fail for any property, show a gray placeholder. Never let a failed photo block PDF generation.

---

## Step 4 — Adjustment Grid (Required for Each Comp)

For each comp, build a line-item adjustment grid. Start with its raw $/sqft, then adjust each category to reflect what it *would have sold for* if it matched the subject. Every adjustment must be a dollar value — no narrative-only adjustments.

**Adjustment symmetry is mandatory:** For every category below, evaluate the difference in both directions. If the subject is superior to the comp → positive adjustment (comp value goes up to match subject). If the subject is inferior to the comp → negative adjustment (comp value goes down). Never leave a material difference unadjusted.

**Adjustment categories:**

| Category | Typical Range | Positive (subject better) | Negative (subject worse) |
|---|---|---|---|
| **A. Location** | ±2–25% | Subject on quieter street, better views, closer to amenities | Subject on busy road, flood zone, less desirable micro-location |
| **B. Square footage** | ±$10–20/sqft per 10% gap | Comp is larger → inflate comp's $/sqft upward | Comp is smaller → deflate comp's $/sqft downward |
| **C. Condition / renovation** | ±3–15% | Comp is more updated; fully remodeled kitchen + baths vs. subject's original | Subject is more updated than comp |
| **D. Lot size** | ~$10–50/sqft difference | Comp has smaller lot | Comp has larger or ADU-viable lot |
| **E. Beds / baths** | ±2–10% | Comp has fewer beds/baths | Comp has more beds/baths |
| **F. Garage** | ±$15–60k | Comp has fewer garage spaces | Comp has more garage spaces |
| **G. Special features** | varies | Comp lacks pool, solar, views that subject has | Comp has pool, solar, views, or other premium subject lacks |
| **H. Sale-to-list signal** | weight only | Comp sold 5%+ over asking → weight higher | Comp sold under asking → assess soft demand vs. overpriced listing |

After applying all adjustments:
- **Adjusted Price** = comp sale price ± all adjustments
- **Adjusted $/sqft** = adjusted price ÷ subject's sqft
- **Net adjustment direction check:** If all adjustments for a given comp are positive, flag and explain — consistently one-directional adjustments suggest cherry-picking

---

## Step 5 — $/sqft Cross-Check (Independent Anchor)

Before building the Value Stack, run an independent $/sqft sanity check:

1. Calculate the **unadjusted median $/sqft** across all comps (raw sold price ÷ comp sqft)
2. Look up or estimate the **zip-code median $/sqft** for this size tier from Zillow/Redfin market data
3. Apply subject's sqft to both figures → two independent value estimates
4. Compare to the adjustment-based value stack. If they diverge by more than 10%, investigate before proceeding — likely an adjustment error or outlier comp skewing results
5. Report both anchors in the Value Stack section as a cross-check

---

## Step 6 — Value Stack

1. List all adjusted $/sqft values from the comps
2. Multiply each by subject's sqft → per-comp value estimate
3. Apply recency + similarity weights (fresher + closer = higher weight)
4. Calculate:
   - **Weighted average adjusted value**
   - **Median adjusted value**
   - **Tight value cluster** — where the majority of comps land (ignore outliers)
   - **$/sqft cross-check range** (from Step 5)
5. Identify:
   - **Low anchor** (most conservative comp)
   - **High anchor** (most generous comp)
   - **Most probable value** — your single best estimate; take a position

**Confidence tier (apply automatically):**
- 5–8 comps, good recency: Standard confidence
- 3–4 comps or 6–12 month recency: Lower Confidence — widen range by 10%, label clearly
- Mixed signals: State which signal is more reliable and why

---

## Step 7 — Final Valuation (list price enters here for the first time)

Now compare the finished estimate to the list price:

- **List price vs. Most Probable Value:** X% above / below / in line
- **Original list price vs. current:** Any price reduction history
- **Verdict:**
  - 🟢 Fairly priced or better — within 3% of estimate, or below estimate
  - 🟡 Slightly elevated — 3–8% above estimate
  - 🔴 Appears overpriced — more than 8% above estimate
  - ⚪ Lower Confidence — insufficient comps; range too wide to issue verdict

Do not reference the list price anywhere in Steps 1–6 outputs.

---

## Step 8 — Market Context

Synthesize comp and search data into 2–4 bullets on market conditions:

- **Inventory / supply:** Tight, balanced, or oversupplied in this zip?
- **Average DOM:** How fast are comparable homes selling? (use cross-checked DOM figures)
- **Price reduction frequency:** Are sellers cutting, or are homes selling near ask?
- **Sale-to-list ratio:** Are comps closing over or under asking? (aggregate across all comps)
- **Pending indicator:** If a pending comp was found, note it here as a directional signal
- **Seasonality:** Is time of year affecting demand or DOM in this market?

---

## Step 9 — Property Positioning

Assess how the subject competes against comps:

- **Wins** — where subject is superior to the median comp
- **Loses** — where subject is inferior to the median comp
- **Buyer risk flags** — long DOM in a hot market, unusual price cut pattern, visible deferred maintenance, location red flags
- Quantify: **Premium or discount vs. median adjusted comp value (% and $)**

---

## Step 10 — Seller Signals

**Seller signals:**
- **DOM read:** Is the market accepting or rejecting this price?
- **Price cut pattern:** How many cuts, total %, original list vs. current?
- **Re-list flag:** If relisted, true DOM is higher — state the real market exposure
- **Equity / flexibility:** Based on last sale price and date, how much room does the seller have?
- **Listing quality:** Professional photos, staging, or stale/vacant presentation?
- **Timing:** Is seasonality working for or against the seller right now?

**Buyer risk flags (required — do not omit):**
- Long DOM in a hot market → potential undisclosed issues; recommend inspection contingency
- Multiple price cuts in a short window → demand is actively rejecting the property
- Re-listed after a prior failed sale → prior buyer may have walked on inspection findings

**Bottom line:** Is the seller motivated? Answer directly. Then state the primary buyer-side risk, if any.

---

## Step 11 — Offer Strategy

| Scenario | Recommended Offer | Rationale |
|---|---|---|
| **Aggressive** (competition likely / fresh listing) | $X | ... |
| **Market** (normal conditions) | $X | ... |
| **Conservative** (stale / motivated seller / buyer has leverage) | $X | ... |

**Risk assessment:**

| Risk Factor | Rating | Detail |
|---|---|---|
| Overpay risk | Low / Medium / High | why |
| Competition likelihood | Low / Medium / High | why |
| Undisclosed issue risk | Low / Medium / High | based on DOM, re-list, price pattern |

---

## Step 12 — Deliver the In-Chat Analysis

Present sections in this order. **Do not reference list price before the Final Valuation section.**

### Subject Property
| Field | Value |
|---|---|
| Address | ... |
| Beds / Baths | X / X |
| Sqft | X,XXX |
| Lot Size | X,XXX sqft |
| Year Built | XXXX |
| Garage / Pool / Solar / ADU | ... |
| School District | ... |
| Days on Market | X days (true DOM if relisted) |
| Last Sale | $X on [date] — owned X years |

### Comparable Sales
| Address | Sold | Price | Sqft | $/sqft | vs. Ask | DOM | Adj. $/sqft | Weight | Notes |
|---|---|---|---|---|---|---|---|---|---|
| ... | Mo/Yr | $X | X,XXX | $XXX | +/−X% | X days | $XXX | X% | Source conflict: Y/N |

*Comp set: X comps found. Confidence tier: Standard / Lower Confidence*

### Adjustment Grid Summary
For each comp: list key line-item adjustments with dollar values — both positive and negative — and a one-line rationale. Flag if all adjustments run one direction.

### $/sqft Cross-Check
- Unadjusted median $/sqft across comps: $XXX → implies $X for subject
- Zip-code median $/sqft (this size tier): $XXX → implies $X for subject
- Consistency with adjustment-based value: consistent / diverges by X%

### Value Stack
- **Adjusted $/sqft range:** $X – $X
- **Weighted average value:** $X
- **Median adjusted value:** $X
- **Tight value cluster:** $X – $X (X of X comps land here)
- **Most probable value:** **$X**
- **Confidence tier:** Standard / Lower Confidence

### Market Context
_(2–4 bullets)_

### Property Positioning
- Wins vs. comps: ...
- Loses vs. comps: ...
- Buyer risk flags: ...
- Premium / discount vs. median: +/−X% ($X)

### Final Valuation
| | |
|---|---|
| **Tight Market Value Range** | $X – $X |
| **Most Likely Value** | **$X** |
| **$/sqft Benchmark** | $XXX |
| **List Price** | $X (original: $X) |
| **List Price vs. Estimate** | X% above / below / in line |
| **Verdict** | 🟢 / 🟡 / 🔴 / ⚪ |

### Offer Strategy
_(Three-scenario table + negotiation leverage + risk assessment)_

### Seller Signal Summary
_(2–3 sentences: seller motivation + primary buyer-side risk)_

### Caveats
Interior condition not verified; comps may be imperfect; Zillow/Redfin data may diverge from MLS. Photos sourced from Zillow listing or Google Street View and may not reflect current condition. This is not a licensed appraisal. Verify with a local agent before making an offer.

---

## Step 13 — Generate PDF Report (Always)

After delivering the in-chat analysis, **always** generate a PDF report automatically. Install dependencies first, then build with ReportLab.

### Install dependencies

```bash
pip install reportlab Pillow requests --break-system-packages -q
```

### PDF structure

Use `reportlab.platypus` (SimpleDocTemplate + Paragraph/Table/Spacer/HRFlowable/Image). Sections must appear in **exactly this order, every run, no exceptions:**

1. **Header** — Property address, report date, "Comparative Market Analysis", "Not a Licensed Appraisal"
2. **Subject Property** — Photo (Zillow listing or Street View, labeled by source) displayed full-width (max 4.5 inches wide, proportional height, centered), or gray placeholder if unavailable. Below: two-column key/value table of all fields *except list price*. If listing history exists (re-lists or price cuts), include a **Listing History** sub-table.
3. **Comparable Sales** — Full comp table: Address | Sold Date | Sold Price | Sqft | $/sqft | Beds/Ba | Yr Built | vs. Ask | DOM | Source Conflict | Weight | Notes. Below: 2-column photo grid with address + source label captions. Gray placeholder if no photo.
4. **Adjustment Grid** — One section per comp with dollar-value line items (both directions), adjusted price, net direction flag if all adjustments run one way.
5. **$/sqft Cross-Check** — Table: unadjusted median $/sqft, zip-code median $/sqft, implied values, consistency assessment.
6. **Value Stack** — (a) comp table; (b) summary metrics table including confidence tier.
7. **Market Context** — Bullets.
8. **Property Positioning** — Wins (✓), Loses (✗), Buyer Risk Flags (⚠), premium/discount line.
9. **Final Valuation** — Summary table with color-coded verdict cell. **First place list price appears in PDF.**
10. **Offer Strategy** — Three-scenario table + negotiation leverage bullets + risk assessment table with color-coded rating cells.
11. **Seller Signal Summary** — Short paragraph covering motivation + buyer-side risk.
12. **Caveats** — 8pt italic disclaimer including photo source notice.

Do not merge, reorder, or omit any section.

### Image helpers

```python
from reportlab.lib.units import inch
from reportlab.platypus import Table, TableStyle, Image, Paragraph
from reportlab.lib import colors
from PIL import Image as PILImage
import os

def make_property_image(photo_path, max_width, max_height=3.5*inch):
    """Scale image to fit within max_width x max_height. Returns None if unavailable."""
    if not photo_path or not os.path.exists(photo_path):
        return None
    try:
        with PILImage.open(photo_path) as img:
            orig_w, orig_h = img.size
        ratio = orig_w / orig_h
        w = min(max_width, orig_w)
        h = w / ratio
        if h > max_height:
            h = max_height
            w = h * ratio
        return Image(photo_path, width=w, height=h)
    except Exception:
        return None

def make_photo_placeholder(width=2.8*inch, height=2.0*inch, label="Photo unavailable"):
    """Gray placeholder box."""
    from reportlab.lib.styles import getSampleStyleSheet
    styles = getSampleStyleSheet()
    t = Table(
        [[Paragraph(f'<font color="#888888" size="8">{label}</font>', styles['Normal'])]],
        colWidths=[width], rowHeights=[height]
    )
    t.setStyle(TableStyle([
        ('BACKGROUND', (0,0), (-1,-1), colors.HexColor('#EEEEEE')),
        ('BOX', (0,0), (-1,-1), 0.5, colors.HexColor('#CCCCCC')),
        ('ALIGN', (0,0), (-1,-1), 'CENTER'),
        ('VALIGN', (0,0), (-1,-1), 'MIDDLE'),
    ]))
    return t
```

### Styling

```python
from reportlab.lib.pagesizes import letter
from reportlab.lib import colors
from reportlab.platypus import SimpleDocTemplate
from reportlab.lib.units import inch

doc = SimpleDocTemplate(
    output_path,
    pagesize=letter,
    rightMargin=0.75*inch, leftMargin=0.75*inch,
    topMargin=0.75*inch, bottomMargin=0.75*inch
)
```

- Title: 18pt bold, centered
- Section headers: 12pt bold, thin rule below
- Body text: 10pt normal
- Tables: alternating light gray rows (`#F5F5F5`), dark header (`#2C3E50`) with white text
- Verdict cell: green (`#27AE60`) / yellow (`#F39C12`) / red (`#E74C3C`) / gray (`#95A5A6`)
- Risk rating cells: same color coding
- Buyer risk flag rows: amber (`#F39C12`) background
- Footer: 8pt gray italic on every page — address + "Not a licensed appraisal • Photo sources: Zillow listing / Street View"

### Output path

Generate filename from subject address: lowercase, spaces/commas → underscores, strip state/zip.
- `123 Main St, Anytown, CA 90000` → `cma_123_main_st.pdf`

In Claude Code, save to the current working directory or a user-specified path.

---

## Tips

- **Zillow photo fetch works in Claude Code** — the network is unrestricted; the `fetch_zillow_hero()` function above will succeed. Always try Zillow photos first; they're listing-quality and show the actual property.
- **Street View is the reliable fallback** — always works for any address, exterior only. Label clearly.
- **Use both Zillow and Redfin** — Redfin often has more accurate MLS-sourced DOM and sold prices, especially in thin markets. Note discrepancies.
- **No Zestimate in the report** — unreliable in low-transaction markets; omit entirely.
- **List price anchoring is the #1 bias risk** — complete the valuation blind to the asking price; only compare at Step 7.
- **A round list price is a psychological anchor** — worth noting in Seller Signals.
- **If relisted to reset DOM**, both Zillow and Redfin often show prior listing history — always check both.
- **Net adjustment direction check**: if all adjustments for a comp run positive, revisit — may be rationalizing.
- **Pending sales**: note as directional signals in Market Context, exclude from comp grid.
- **Buyer risk flags are mandatory**: always evaluate long DOM, re-list history, and price cut patterns for what they might signal beyond seller motivation.
- **Fewer than 5 comps**: state count explicitly, widen range 10%, label confidence tier.
