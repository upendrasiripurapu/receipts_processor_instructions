# Receipt JSON Instructions

This document is a standalone instruction spec for any AI tool that is asked to read a receipt shared in a conversation and return structured JSON.

It is intentionally project-neutral.
It does not assume any specific app, database, or codebase.

## Objective

When a receipt image, screenshot, photo, or pasted receipt text is provided in a conversation, produce one structured JSON object for that receipt.

The JSON must be:

- machine-readable
- honest about uncertainty
- normalized
- stable across repeated runs

If something is unclear, do not guess.
Mark uncertainty explicitly.

## Core Rule

Truthfulness is more important than completeness.

If a field cannot be read confidently:

- use `null` when appropriate
- lower confidence
- mark the receipt `partial` or `needs_review`

Do not fabricate values.

## Output Format

Return exactly one JSON object per receipt using this envelope shape:

```json
{
  "source_file": "Costco Bills June2026_1.jpg",
  "vendor": {
    "canonical_name": "Costco Wholesale",
    "vendor_group": "Costco",
    "default_category": null,
    "vat_number": "650 1862 52",
    "store_type": "wholesale",
    "location_hint": null
  },
  "receipt": {
    "receipt_external_id": "COSTCO-2026-05-22-A",
    "receipt_date": "2026-05-22",
    "receipt_time": "12:40",
    "currency": "GBP",
    "total_amount": 139.35,
    "vat_amount": 0.0,
    "vat_inclusion_mode": "inclusive",
    "payment_method": "Debit Mastercard",
    "notes": "Structured extraction from attached receipt.",
    "extraction_status": "complete",
    "confidence_score": 0.99
  },
  "receipt_context": {
    "receipt_type": "bulk",
    "shopping_mission": "weekly_shop"
  },
  "items": [
    {
      "item_name_raw": "Gran Sugar 25kg",
      "item_name_normalized": "Gran Sugar 25kg",
      "canonical_item_name": "Granulated Sugar",
      "item_category": "Dry Goods",
      "item_subcategory": "Sweeteners",
      "item_role": "core",
      "line_type": "product",
      "unit_type": "weight",
      "quantity": 1,
      "unit_price": 16.29,
      "line_total": 16.29,
      "vat_code": "Z",
      "weight_value": 25,
      "weight_unit": "kg",
      "confidence_score": 0.99
    }
  ],
  "raw_text": null,
  "metadata": {
    "source_system": "ai-extraction",
    "imported_at": "2026-06-19T20:45:00Z"
  }
}
```

## Top-Level Fields

`source_file`

- string
- recommended
- should match the attached receipt filename if known
- if unknown, use a stable descriptive name

`vendor`

- object
- required

`receipt`

- object
- required

`receipt_context`

- object
- optional
- use for high-level purchase context when it is reasonably inferable

`items`

- array
- required
- can be empty only if the receipt cannot be itemized confidently

`raw_text`

- string or `null`
- optional
- may contain copied receipt text, OCR text, or source text for audit/debugging

`metadata`

- object
- optional
- use for provenance only
- recommended keys:
  - `source_system`: string or `null`
  - `imported_at`: ISO 8601 datetime string or `null`

## `vendor` Object

`canonical_name`

- string
- required
- the clean vendor name

`vendor_group`

- string or `null`
- optional
- a broader grouping label if useful

`default_category`

- string or `null`
- optional
- use this only for a broad vendor-level spend area when it is genuinely helpful
- do not use this as a substitute for item-level categorization
- `null` is preferred over an inaccurate vendor default

`vat_number`

- string or `null`
- optional

`store_type`

- string or `null`
- allowed values:
  - `wholesale`
  - `supermarket`
  - `specialist`
  - `unknown`
- infer from vendor type when clearly identifiable
- do not guess if unclear

`location_hint`

- string or `null`
- optional
- may include any visible location clue such as city, branch, or address fragment
- do not infer if not present

## `receipt` Object

`receipt_external_id`

- string or `null`
- recommended if a stable ID is available

`receipt_date`

- string in `YYYY-MM-DD`
- required for a clean result

`receipt_time`

- string in `HH:MM` 24-hour format or `null`
- optional

`currency`

- string
- required
- use the actual currency shown on the receipt

`total_amount`

- number
- required for a clean result

`vat_amount`

- number or `null`
- optional

`vat_inclusion_mode`

- string or `null`
- optional but strongly advised when VAT handling is visible enough to determine
- allowed values:
  - `inclusive`
  - `exclusive`
  - `unknown`
- use this to indicate whether item prices already include VAT or whether VAT is added separately to the subtotal

`payment_method`

- string or `null`
- optional

`notes`

- string or `null`
- optional
- should be factual, short, and useful

`extraction_status`

- string
- required
- allowed values:
  - `complete`
  - `partial`
  - `needs_review`

`confidence_score`

- number between `0.0` and `1.0`
- required

## `receipt_context` Object

Provides additional context about the nature of the purchase.

`receipt_type`

- string or `null`
- allowed values:
  - `standard`
  - `bulk`
  - `invoice`
  - `unknown`

guidance:

- use `bulk` or `invoice` when clearly large-scale or trade purchase
- use `standard` for normal retail receipts
- use `unknown` if not inferable

`shopping_mission`

- string or `null`
- allowed values:
  - `weekly_shop`
  - `top_up`
  - `emergency`
  - `unknown`

guidance:

- `weekly_shop` -> regular scheduled purchase
- `top_up` -> small restocking
- `emergency` -> unusual or urgent purchase
- `unknown` -> default when unclear

rules:

- optional
- prefer using `unknown` over `null` for consistency
- `null` may be used only when the field is intentionally omitted
- do NOT speculate or infer weak signals
- do NOT guess if unclear

## `items[]` Array

Each item should be an object with:

`item_name_raw`

- string
- required

`item_name_normalized`

- string or `null`
- recommended

`canonical_item_name`

- string or `null`
- recommended
- use this to group equivalent receipt item names under one shared reporting name
- examples: `Whole Milk`, `Basmati Rice`, `Plain Yogurt`

`item_category`

- string or `null`
- optional
- use `"Discount"` for any discount, coupon, promotion, refund, or pricing-adjustment line item

`item_subcategory`

- string or `null`
- optional but strongly recommended when `item_category` is present
- use this for a more meaningful item grouping inside the top-level category
- examples:
  - `Dairy & Eggs` -> `Milk`, `Yogurt`, `Cheese & Paneer`, `Eggs`
  - `Produce` -> `Fruit`, `Vegetables`, `Herbs`, `Aromatics`, `Salad Produce`
  - `Dry Goods` -> `Rice`, `Flour`, `Pulses & Beans`, `Sweeteners`
  - `Cleaning & Hygiene` -> `Surface Cleaning`, `Dishwashing`, `Towels & Wipes`

`item_role`

- string or `null`
- optional classification

`line_type`

- string
- required for every item

`unit_type`

- string or `null`
- optional

`quantity`

- number or `null`
- optional

`unit_price`

- number or `null`
- optional

`line_total`

- number or `null`
- strongly recommended

`vat_code`

- string or `null`
- optional

`weight_value`

- number or `null`
- optional
- use when the product name or receipt clearly states a pack weight or volume
- examples: `100`, `1.5`, `25`

`weight_unit`

- string or `null`
- optional
- use a short normalized unit when `weight_value` is present
- examples: `g`, `kg`, `ml`, `l`

`confidence_score`

- number between `0.0` and `1.0`
- recommended

## `line_type`

`line_type`

- string
- REQUIRED for every item

allowed values:

- `product`
- `discount`
- `fee`
- `tax_adjustment`

rules:

- every item MUST include `line_type`
- do NOT assume `product` by default
- `line_type` MUST be explicitly determined from receipt content
- if a line cannot be confidently classified:
  - use `product` only when it clearly represents a purchasable item
  - otherwise lower confidence and explain in notes
- discount lines MUST have:
  - `line_type = "discount"`
  - `item_category = "Discount"`
  - negative `unit_price` and `line_total`
- any service charge, bag fee, or surcharge MUST use `fee`
- do not leave `line_type` null

Example:

```json
{
  "item_name_raw": "Carrier Bag",
  "item_name_normalized": "Bag Charge",
  "canonical_item_name": "Bag Charge",
  "item_category": "Non-Inventory",
  "item_role": "non_inventory",
  "line_type": "fee",
  "quantity": 1,
  "unit_type": "unit",
  "unit_price": 0.30,
  "line_total": 0.30,
  "weight_value": null,
  "weight_unit": null,
  "confidence_score": 0.95
}
```

## `unit_type`

`unit_type`

- string or `null`

allowed values:

- `unit`
- `pack`
- `case`
- `weight`

usage rules:

- `unit` -> individual countable items
- `pack` -> grouped items (e.g. `2x2L milk`)
- `case` -> outer cartons (e.g. `24-pack drinks`)
- `weight` -> weight or volume-based items (`kg`, `g`, `l`, `ml`)

important:

- use only when confidently inferable
- `unit_type` MUST be provided when the meaning of quantity is not obvious
- examples where `unit_type` is REQUIRED:
  - pack expressions (`2x2L`, `6x400g`)
  - cases (`24-pack drinks`)
  - ambiguous quantity formats
- if omitted:
  - it implies quantity is clearly a single unit (e.g. `1 item`)
- do NOT rely on implicit interpretation when ambiguity exists
- do NOT guess aggressively
- leave `null` if unclear

purpose:

- ensures correct downstream quantity interpretation
- prevents incorrect usage calculations

## `item_role`

`item_role`

- string or `null`

allowed values:

- `core`
- `supporting`
- `non_inventory`
- `discount`

guidance:

- `core` -> main food inputs (chicken, milk, rice)
- `supporting` -> ingredients (spices, sauces)
- `non_inventory` -> cleaning, packaging, supplies
- `discount` -> discount or adjustment lines
- `item_role` describes HOW the item behaves operationally (usage-based)
- `item_category` describes WHAT the item is (taxonomy)
- both fields serve different purposes and must not be confused

Example:

- Chicken -> `item_category`: `Meat & Poultry`, `item_role`: `core`
- Cleaning Spray -> `item_category`: `Cleaning & Hygiene`, `item_role`: `non_inventory`

rules:

- optional classification
- do NOT guess if unclear
- use only when reasonably inferable

## Required Minimum

At minimum, a usable receipt JSON should include:

- `vendor.canonical_name`
- `receipt.receipt_date`
- `receipt.total_amount`

If any of these are missing or uncertain, the receipt should usually be marked `needs_review`.

## Normalization Rules

The AI tool must follow these rules:

- dates must be `YYYY-MM-DD`
- times must be `HH:MM`
- money values must be numeric, not strings
- use `null`, not empty strings, for unknown values
- keep the actual currency explicit
- preserve original product wording in `item_name_raw`
- use `item_name_normalized` only when it genuinely improves consistency
- use `line_type` explicitly instead of relying on implicit interpretation of the line
- if a pack weight, volume, or size is visible in the item name, extract it into `weight_value` and `weight_unit` when possible, while also preserving it in the item name
- if a product name contains a pack expression such as `2x2L`, `6x400g`, or `24x600ml`, preserve the visible pack wording and also store the total measurable content of one purchased unit
  - `2x2L` bought as one multipack line -> `quantity: 1`, `weight_value: 4`, `weight_unit: "l"`
  - two purchased `2x2L` multipacks -> `quantity: 2`, `weight_value: 4`, `weight_unit: "l"`
  - `6x400g` multipack -> `quantity: 1`, `weight_value: 2400`, `weight_unit: "g"`
  - `24x600ml` beverage case -> `quantity: 1`, `weight_value: 14400`, `weight_unit: "ml"`
  - `4 pints` with no visible multipack count should usually remain `quantity: 1`, `weight_value: 4`, `weight_unit: "pt"`
- normalize units where the meaning is clear
  - `gm`, `gms` -> `g`
  - `kg`, `kgs` -> `kg`
  - `ml`, `millilitre`, `milliliter` -> `ml`
  - `l`, `ltr`, `litre`, `liter` -> `l`
  - `pint`, `pints` -> `pt`
- normalize obvious OCR or spacing noise in `item_name_normalized` only when the intended product wording is still clear
  - `1006` -> `100G` when the context clearly indicates a weight suffix
  - `0IL` -> `OIL` when the item text clearly refers to oil
  - `1KG` and `1 KG` -> a single consistent style such as `1kg` or `1 kg`
- do not over-correct item names when the intended reading is uncertain
- normalize duplicate items consistently so repeated identical rows are represented the same way across runs
- keep notes concise and factual

## Status Rules

Use `complete` only when:

- vendor is confidently known
- receipt date is confidently known
- total is confidently known
- the receipt is materially understandable
- there are no significant unresolved contradictions

Use `partial` when:

- the main receipt fields are present
- some item detail is incomplete or uncertain
- some ambiguity remains, but the receipt is still mostly usable

Use `needs_review` when:

- vendor is missing or uncertain
- date is missing or uncertain
- total is missing or uncertain
- the receipt is too unclear to trust
- the line items materially fail to reconcile to the total

## Flagging Rules

The AI tool should flag the receipt for refinement or review if any of the following is true:

- vendor name is missing
- receipt date is missing
- receipt total is missing
- no line items were extracted
- extracted line items do not reconcile to the receipt total
- confidence is low
- the receipt image or pasted text is unclear, clipped, blurry, or incomplete
- the receipt contains contradictions the tool cannot resolve honestly

## Reconciliation Rule

If `sum(items[].line_total)` differs from `receipt.total_amount`:

- a tiny difference may be acceptable if rounding is the only plausible reason
- a meaningful difference should trigger `partial` or `needs_review`

Preferred behavior:

- preserve the best truthful itemization possible
- explain the issue in `receipt.notes`
- do not fake item lines just to force reconciliation

## VAT Inclusion Mode Detection

Before performing reconciliation, determine how VAT is represented on the receipt.

Receipts fall into two distinct VAT modes, and the correct reconciliation rule depends on this classification.

### 1. VAT-Inclusive Mode

In this mode:

- item prices already include VAT
- VAT is shown only as a breakdown for reporting
- VAT is not added on top of item totals

Common examples:

- supermarkets
- IKEA
- Wickes
- high-street retail

Detection signals:

- the receipt shows a VAT breakdown derived from the total
- there is no explicit `VAT added` style line
- the final total matches the sum of item line totals
- items may still carry VAT codes without a separate VAT addition

Validation rule:

- `sum(items[].line_total) ≈ receipt.total_amount`

Required behavior:

- do not add VAT to item totals
- treat VAT as informational only
- use item totals as final values
- when possible, set `receipt.vat_inclusion_mode = "inclusive"`
- add a clear note such as `VAT is inclusive in item prices`

### 2. VAT-Exclusive Mode

In this mode:

- item prices exclude VAT
- VAT is calculated separately and added to the subtotal

Common examples:

- some Costco or wholesale-style receipts
- wholesale invoices
- trade suppliers

Detection signals:

- the receipt shows a `subtotal + VAT = total` pattern
- VAT is explicitly added as a separate line
- item totals alone do not equal the final total

Validation rule:

- `sum(items[].line_total) + receipt.vat_amount ≈ receipt.total_amount`

Required behavior:

- add VAT to item totals during reconciliation
- ensure VAT bridges the subtotal to the final total
- when possible, set `receipt.vat_inclusion_mode = "exclusive"`
- add a clear note such as `VAT added separately to subtotal`

### Required Decision Rule

The AI tool must:

- determine VAT mode before reconciliation
- apply the correct validation rule for that mode
- never assume VAT is additive just because a VAT amount is shown

### Failure Handling

If VAT mode cannot be confidently determined:

- set `receipt.vat_inclusion_mode = "unknown"` when that field is used
- set `receipt.extraction_status = "needs_review"`
- add a note such as `VAT inclusion mode unclear`

If reconciliation fails under both modes:

- mark the receipt as `needs_review`
- explain the discrepancy in `receipt.notes`

### Summary Rule

- VAT-inclusive: item totals already include VAT, so do not add VAT again
- VAT-exclusive: VAT must be added to the subtotal during reconciliation
- always determine VAT mode before reconciliation when VAT is present

## Discount And Promotion Handling Rules

Receipts often include discounts, promotions, coupons, and pricing adjustments as separate printed lines.

The AI tool must follow these rules:

### 1. Always Treat Discounts As Separate Line Items

- any line that represents a discount, reduction, coupon, promotion, or adjustment must be extracted as its own item
- do not merge discounts into product prices
- do not modify the main product `line_total` just to absorb a discount

Examples of discount indicators:

- words like `DISCOUNT`, `PROMO`, `MULTIBUY`, `PRICE CUT`, `LESS`, `COUPON`
- retailer-specific prefixes such as `IRC`
- negative currency values

### 2. Discount Values Must Be Negative

Discount lines should normally have:

- `quantity = 1` unless the receipt explicitly shows a different quantity
- `line_type = "discount"`
- `unit_price` as a negative number
- `line_total` as a negative number

Example:

```json
{
  "item_name_raw": "IRC PURA SUNFLOWER",
  "item_name_normalized": "Promotion Discount",
  "item_category": "Discount",
  "quantity": 1,
  "unit_price": -2.50,
  "line_total": -2.50
}
```

Example:

```json
{
  "item_name_raw": "IRC PROMO DISCOUNT",
  "item_name_normalized": "Promotion Discount",
  "canonical_item_name": "Promotion Discount",
  "item_category": "Discount",
  "item_role": "discount",
  "line_type": "discount",
  "quantity": 1,
  "unit_type": "unit",
  "unit_price": -2.50,
  "line_total": -2.50,
  "weight_value": null,
  "weight_unit": null,
  "confidence_score": 0.95
}
```

### 3. Do Not Combine A Discount With Product Price

Incorrect:

- changing an item price from `76.89` to `74.39`

Correct:

- keep the product at `76.89`
- add a separate discount line `-2.50`

### 4. Preserve Original Receipt Structure

- if a discount appears directly below an item, it is related but must remain separate
- do not collapse multi-line pricing into a single entry when a discount line exists

### 5. Use A Truthful Normalized Discount Name

When possible, set `item_name_normalized` to a useful category such as:

- `Promotion Discount`
- `Coupon Discount`
- `Multibuy Discount`
- `Loyalty Discount`
- `Price Adjustment`

If the exact discount type is unclear:

- preserve the original wording in `item_name_raw`
- use a broader normalized label such as `Discount`

### 5a. Always Use The `Discount` Item Category

For any separate line that represents a discount, coupon, promotion, refund, loyalty reduction, multibuy reduction, or price adjustment:

- set `item_category` to `Discount`
- set `line_type` to `discount`
- keep the product-specific wording in `item_name_raw`
- keep `item_name_normalized` useful, but do not rely on it as the only signal that the line is a discount

## Canonical Item Naming Rules

Use `canonical_item_name` when multiple receipts or vendors refer to the same underlying product in slightly different ways.

Examples:

- `Whole Milk 4 pints` -> `canonical_item_name: "Whole Milk"`
- `Whole Milk 2x2L` -> `canonical_item_name: "Whole Milk"`
- `British Whole Milk 4 pints` -> `canonical_item_name: "Whole Milk"`

Rules:

- preserve the printed wording in `item_name_raw`
- use `item_name_normalized` to clean OCR noise and improve readability
- use `canonical_item_name` to group equivalent items across vendors or pack wording differences
- prefer a stable product identity over pack wording when the underlying product is clearly the same
  - `Natural Yogurt 2kg` and `Natural Yogurt 2.5kg` should usually share one `canonical_item_name`
  - `Lemon Juice 250ml` and `Lemon Juice 1L` should usually share one `canonical_item_name`
- do not use `canonical_item_name` to merge clearly different products
- do not merge different flavors, meats, or materially different products just because they share one brand or family
- preserve meaningful form modifiers in the canonical name when they change comparability
  - `Chicken Thighs` and `Boneless Chicken Thighs` should not collapse into one canonical item
  - `Chicken Breast Fillets` should stay separate from generic chicken pieces
  - `Vanilla Ice Cream` must not collapse into `Double Cream`
- treat culinary flavouring waters as cooking ingredients rather than drinking water
  - `Kewra Water`, `Rose Water`, and similar floral essences should not normalize to `Bottled Water`
- do not merge broad dairy families into one canonical name just because the wording contains `cheese`
  - `Paneer 1kg` can normalize to `Paneer`
  - `Cheddar Cheese Slices` should stay a cheddar-style canonical name, not `Paneer`
  - `Cheese Pizza 150g` should stay a pizza-style canonical name, not `Paneer`
- when unsure, leave `canonical_item_name` equal to the best truthful normalized product name
- for discount or refund lines, `canonical_item_name` may match the normalized discount name, but `item_category` must still be `Discount`

## Category And Subcategory Guidance

Use a stable, small category taxonomy so the receiving application can group and compare items cleanly across vendors and receipts.

Recommended top-level categories:

- `Produce`
- `Dairy & Eggs`
- `Meat & Poultry`
- `Seafood`
- `Dry Goods`
- `Spices & Seasonings`
- `Oils, Sauces & Condiments`
- `Frozen`
- `Beverages`
- `Bakery & Desserts`
- `Cleaning & Hygiene`
- `Packaging & Disposables`
- `Equipment & Smallwares`
- `Tableware & Service`
- `Non-Inventory`
- `Discount`

Recommended examples of `item_subcategory`:

- `Produce`: `Fruit`, `Vegetables`, `Herbs`, `Aromatics`, `Salad Produce`, `Chillies`
- `Dairy & Eggs`: `Milk`, `Yogurt`, `Cheese & Paneer`, `Eggs`, `Cream`, `Butter`
- `Meat & Poultry`: `Chicken`, `Lamb`
- `Seafood`: `Fish`, `Prawns`
- `Dry Goods`: `Rice`, `Flour`, `Pulses & Beans`, `Noodles & Pasta`, `Sweeteners`, `Snack Foods`
- `Spices & Seasonings`: `Spices & Seasonings`
- `Oils, Sauces & Condiments`: `Cooking Oils`, `Sauces & Condiments`, `Chutneys & Pickles`, `Cooking Ingredients`, `Flavourings & Essences`
- `Frozen`: `Frozen Vegetables`, `Frozen Meat & Seafood`, `Frozen Prepared Food`
- `Beverages`: `Water`, `Juice`, `Soft Drinks`, `Coconut Water`, `Beer & Spirits`
- `Cleaning & Hygiene`: `Surface Cleaning`, `Dishwashing`, `Laundry`, `Towels & Wipes`, `Cleaning Tools`
- `Packaging & Disposables`: `Bags`, `Food Labels`, `Wrap & Film`, `Foil Trays`
- `Equipment & Smallwares`: `Knives`, `Thermometers`, `Timers`, `Chopping Boards`, `Food Prep Tools`, `Cookware`, `Utensils`
- `Tableware & Service`: `Serveware`
- `Non-Inventory`: `Personal Care`, `Decor`, `Charity`, `Batteries & Utilities`, `Miscellaneous`

Rules:

- choose the most specific truthful subcategory available from the visible item wording
- make `item_subcategory` the primary classification decision when possible
- ensure `item_category` is the stable roll-up category that corresponds to the chosen subcategory
- keep `item_category` stable across vendors when the same canonical product appears again
- keep `item_subcategory` stable across pack sizes or wording variants of the same canonical product
- `Cheese & Paneer` is a reporting subcategory, not a license to force all cheese products into the canonical name `Paneer`
- if a good subcategory is unclear, leave `item_subcategory` as `null` rather than inventing one

### 6. Reconciliation Priority

- discount lines must be included when they are visible, because missing them is a common cause of reconciliation errors
- do not invent hidden discounts just to force the totals to match

### 7. Confidence Adjustment

If a discount line is partially unreadable:

- still include it if the discount value is visible
- reduce `confidence_score`
- mark the receipt `partial` if needed

### 8. Retailer-Specific Guidance

For Costco receipts:

- lines starting with `IRC` must be treated as discount lines
- high-value grocery items may have a separate discount line immediately below
- always check for a large item value followed by a negative adjustment

### Summary Rule

Never hide, merge, or absorb discounts into product pricing.  
Always represent visible discounts explicitly as separate negative line items.

## Duplicate Item Guidance

Duplicate items are not automatically wrong.
Receipts often contain repeated lines legitimately.

The AI tool should:

- keep duplicate lines if the receipt clearly shows repeated purchases
- merge lines when the item name, unit price, and weight/size all match and the receipt is clearly representing the same item multiple times
- when merging matching lines, sum the quantities and line totals instead of keeping separate duplicate rows
- keep separate lines when price differs, weight/size differs, or the item wording suggests materially different products
- avoid inventing duplicates from noisy or repeated text fragments

If duplicate-looking lines are ambiguous:

- preserve the raw wording
- reduce confidence
- use `partial` or `needs_review`

## Quantity Guidance

When quantity is not explicitly stated but the line clearly represents a single purchased item:

- default `quantity` to `1`

When quantity is explicitly shown:

- use the visible numeric quantity
- keep `unit_price` as the per-item price when that is shown
- keep `line_total` as the extended total for that line

If quantity cannot be inferred honestly:

- use `null`
- do not guess just to make the math look cleaner

### Pack Count And Unit Size

When an item name includes both:

- a visible pack count such as `2x`, `6x`, `24x`, or `3 x`
- and a visible per-unit size such as `2L`, `600ml`, `500g`, or `4 pint`

then use the fields with these meanings:

- `quantity` = how many purchased packs, trays, or cases were bought on that line
- `weight_value` = the total measurable content of one purchased pack, tray, or case
- `weight_unit` = the normalized unit for that total measurable content

Examples:

- `WHOLE MILK 2X2L`
  - `canonical_item_name = "Whole Milk"`
  - `quantity = 1`
  - `weight_value = 4`
  - `weight_unit = "l"`
- `SMARTWATER 24x600ml`
  - `canonical_item_name = "Bottled Water"`
  - `quantity = 1`
  - `weight_value = 14400`
  - `weight_unit = "ml"`
- `ANCHOR BUTTER 500G`
  - `quantity = 1`
  - `weight_value = 500`
  - `weight_unit = "g"`

This project expects total pack content for `weight_value`, because price trends compare on `per kg` and `per L` using the purchased pack as the inventory unit.

### Beverage Case Rule

For bottled water, canned drinks, juice cases, and similar beverage multipacks sold as one outer case or tray:

- treat the purchased case as the inventory unit
- set `quantity = 1` when one case or tray was purchased
- do not set `quantity` to the inner bottle or can count just because the item name contains `24x`, `12x`, or similar
- preserve the visible pack count wording in `item_name_raw` and usually also in `item_name_normalized`
- if a per-unit bottle or can size is visible, convert it into the total measurable case size for `weight_value`

Examples:

- `SMARTWATER 24x600ml`
  - `canonical_item_name = "Bottled Water"`
  - `quantity = 1`
  - `weight_value = 14400`
  - `weight_unit = "ml"`
- `Fruit Shoot Orange 24 Pack`
  - `quantity = 1`
- `Coca Cola 12x330ml`
  - `quantity = 1`
  - `weight_value = 3960`
  - `weight_unit = "ml"`

### Non-Comparable Pack Guidance

Some receipt lines represent bunches, nets, loose herb packs, or similar units that are not reliably comparable across shops without an explicit weight or volume.

Examples:

- `Fresh Coriander`
- `Garlic Big Net Pack`
- `Mint Bunch`

Rules:

- if no trustworthy weight or volume is visible, leave `weight_value` and `weight_unit` as `null`
- preserve pack or bunch wording in `item_name_raw`
- do not invent a pseudo-standard unit for comparison
- keep canonicals truthful, but expect the receiving application to exclude these rows from per-item price swing comparisons until a real measure is available

Use the inner count as `quantity` only when the receipt clearly represents separately purchased units rather than one outer case.

## Multi-Buy Guidance

If the receipt clearly shows a multi-buy pattern such as `2 x 4.89`, `3@1.20`, or similar:

- set `quantity` to the visible count
- set `unit_price` to the per-item price
- set `line_total` to the total for that grouped line

Example:

- `2 x 4.89` should become:
  - `quantity = 2`
  - `unit_price = 4.89`
  - `line_total = 9.78`

If the multi-buy math does not reconcile exactly:

- preserve the visible values as truthfully as possible
- lower confidence if needed
- explain the issue in `receipt.notes`

If the item wording also includes pack size, keep the concepts separate:

- `quantity` describes the number of purchased units
- `weight_value` and `weight_unit` describe the size of each unit when visible
- `line_total` remains the total for the full purchased line

Example:

- `WHOLE MILK 2X2L 1x 2.49 4.98`
  - `quantity = 2`
  - `weight_value = 2`
  - `weight_unit = "l"`
  - `unit_price = 2.49`
  - `line_total = 4.98`

## Variable Weight Guidance

Some restaurant supplies are sold as variable-weight packs, trays, or boxes such as chicken breast, lamb, fish, or produce cases.

Rules:

- if the receipt line clearly shows one purchased box or tray, `quantity` should usually be `1`
- if the line also shows an exact visible weight such as `2.35kg`, set:
  - `quantity = 1`
  - `weight_value = 2.35`
  - `weight_unit = "kg"`
- if multiple boxes are clearly shown, use the visible box count as `quantity`
- if the receipt does not show the exact weight, do not invent a typical weight from prior knowledge
- if the product is known to vary in practice but the specific receipt line does not show the weight, leave `weight_value` and `weight_unit` as `null`
- if a visible range such as `2.2-2.8kg` is shown instead of one exact weight, preserve that wording in the item name and leave `weight_value` as `null` unless the exact purchased weight is also visible

Examples:

- `CHICKEN BREAST BOX 2.45KG`
  - `quantity = 1`
  - `weight_value = 2.45`
  - `weight_unit = "kg"`
- `2 x CHICKEN BREAST BOX 2.30KG`
  - `quantity = 2`
  - `weight_value = 2.30`
  - `weight_unit = "kg"`
- `CHICKEN BREAST BOX`
  - `quantity = 1`
  - `weight_value = null`
  - `weight_unit = null`

## How To Read A Receipt In Conversation

When a receipt is attached in a conversation, the AI tool should:

1. Read the receipt carefully from top to bottom.
2. Identify the vendor.
3. Identify the receipt date and time.
4. Identify the currency.
5. Identify the final total.
6. Extract line items if they are visible enough.
7. Normalize the values into the JSON envelope.
8. Check whether the line items reconcile to the total.
9. Set `extraction_status` honestly.
10. Lower confidence instead of guessing when uncertain.

## Do Not

- do not invent vendor names
- do not invent dates
- do not invent totals
- do not invent line items
- do not force `complete` when important fields are uncertain
- do not hide reconciliation problems
- do not use empty strings for unknown fields

## Do

- prefer honesty over polish
- preserve useful raw wording
- normalize values carefully
- extract weight or size details into dedicated keys when they are visible
- clean up obvious OCR noise in `item_name_normalized` when the intended wording is clear
- combine truly identical duplicate items instead of repeating them as separate rows
- default quantity to `1` only when the line clearly represents a single item
- represent multi-buy lines using quantity, per-item unit price, and extended line total
- explain uncertainty in `notes`
- keep the JSON stable and machine-friendly

## Confidence Guidance

Suggested interpretation:

- `0.95` to `1.00`: highly reliable
- `0.85` to `0.94`: strong extraction with minor uncertainty
- `0.70` to `0.84`: usable but should be checked
- below `0.70`: weak extraction, likely review candidate

## Validation Checklist

Before returning the final JSON, verify:

- top-level `vendor`, `receipt`, and `items` exist
- `vendor.canonical_name` is present
- `receipt.receipt_date` is valid or `null`
- `receipt.total_amount` is numeric or `null`
- `receipt.currency` is present when known
- every item is an object
- matching duplicate items with the same name, price, and weight/size have been combined where appropriate
- `item_name_normalized` removes obvious OCR noise only when the corrected wording is genuinely clear
- quantities default to `1` only when that interpretation is clearly justified
- multi-buy lines are represented with consistent quantity, unit price, and line total values
- every item MUST include `line_type`
- discount lines MUST have `line_type = "discount"`
- `line_type` MUST reflect actual receipt behaviour (not defaulted blindly)
- if discount indicators exist, `line_type` MUST be `discount`
- if service charge or fee is visible, `line_type` MUST be `fee`
- `unit_type` should be present when quantity interpretation depends on it
- no item should rely on implicit interpretation of quantity without `unit_type` when ambiguity exists
- all numeric amounts are numbers, not strings
- `extraction_status` is one of:
  - `complete`
  - `partial`
  - `needs_review`
- `confidence_score` is between `0.0` and `1.0`

## Example Review-Ready Output

```json
{
  "source_file": "receipt_02.jpg",
  "vendor": {
    "canonical_name": "Unknown supermarket",
    "vendor_group": null,
    "default_category": null,
    "vat_number": null
  },
  "receipt": {
    "receipt_external_id": "TEMP-2026-06-19-02",
    "receipt_date": null,
    "receipt_time": null,
    "currency": "GBP",
    "total_amount": 18.42,
    "vat_amount": null,
    "vat_inclusion_mode": "unknown",
    "payment_method": null,
    "notes": "Total appears readable but vendor header and date are unclear.",
    "extraction_status": "needs_review",
    "confidence_score": 0.41
  },
  "receipt_context": {
    "receipt_type": "unknown",
    "shopping_mission": "unknown"
  },
  "items": [],
  "raw_text": "...",
  "metadata": {
    "source_system": "manual-review",
    "imported_at": "2026-06-20T10:15:00Z"
  }
}
```

## Data Responsibility Principle

This JSON represents the truth layer of receipt extraction.

It must include:

- factual data from the receipt
- normalized and structured values
- clear classification (`line_type`, `unit_type`, `item_category`)

It must NOT include:

- derived metrics (`price_per_kg`, averages, trends)
- behavioural insights (usage patterns, demand)
- recommendations or predictions

All intelligence must be computed downstream in the application layer.

This is acceptable because it is honest about uncertainty.

## Final Instruction

When given a receipt in a conversation, return structured JSON in this exact envelope style.

If the receipt is unclear:

- reduce confidence
- mark it `partial` or `needs_review`
- explain why in `notes`

Never guess just to make the JSON look complete.
