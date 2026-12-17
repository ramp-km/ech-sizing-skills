---
name: ech-search-sizing-skill
description: Build a short slide deck (sizing considerations, ECH deployment architecture, ballpark estimate breakup) from the Elastic Cloud Hosted (ECH) sizing calculator Google Sheet, using the Search and Vector Search / Disk BBQ tabs. Use this whenever the user shares the Elastic sizing calculator sheet or asks for an ECH sizing deck, architecture slide, ballpark estimate or cost breakup for an Elastic customer, a POC or an account team, even if they only say "make slides from this calculator" or name tabs like "Search - LEX" or "Vector Search & BBQ".
---

# ECH search sizing deck

Turn the Elastic Cloud Hosted sizing calculator into a clean 3-slide deck a field engineer can show a customer.
The deck is built as a Slides-type artifact (see "Building the deck"); fall back to a .pptx only if the user asks.

## Workflow

1. **Read the sheet.** Get the spreadsheet ID from the link. Call `get_spreadsheet` for tab names, then
   `get_values` on the tabs the user named (default: `Search - <config>` and `Vector Search & BBQ - Calculator - <config>`).
   Look up the node SKUs in the `Specs` tab. Layout and cell hints: `references/sheet-map.md`.
2. **Extract the facts** into a short working note (inputs, instances, per-component RAM, annual USD by line,
   Disk BBQ inputs and price). Flag anything that is `#N/A`, inconsistent, or that the sheet does not state.
3. **Build the three slides** below, one slide each, in this order and no extra cover or thank-you slide.
4. **Hand over** with the link, then list: derived ("≈") values, sheet errors you hit, and any assumption.
   Do not claim you checked the render unless you did.

The user decides what goes on each slide, so never add content they have not asked for. Past decisions below
come from the user's own edits; follow them as defaults, and let the user override.

## Slide 1: Sizing considerations

Show only the customer-facing inputs, as two labelled groups of stat cards and nothing else (no callout or summary sentence under them).

- **Lexical search:** documents, average doc size, peak query + ingest operations per second, average query time.
- **Disk BBQ vector search:** vectors, vectors per doc (chunks), dimensions, index type (Disk BBQ).

Leave out the calculation chain (threads, vCPU, RAM, storage, CPU-bound or storage-bound), replicas, reserved
storage and the DTS add-on, and leave out quantization size, centroids, footprint tables, deployment and cost.
The user found these too detailed for a sizing-considerations slide; the numbers live on the next two slides.

## Slide 2: ECH deployment architecture

Header chips: provider, region, availability zones, cluster total. The cluster total adds up the nodes drawn on this slide (data + master + Kibana, plus ML / Integrations if provisioned) and excludes the Disk BBQ nodes: total RAM, total vCPU, total storage (each component's total RAM x the Specs ratios; the data tier's vCPU and storage come from the sheet). In the LEX example: 120 + 3 + 8 = 131 GB RAM, 64 + 1.6 + 4.3 ≈ 70 vCPU, 3.24 + 0.08 + 0.22 ≈ 3.5 TB. Put tier and channel in
the eyebrow line (e.g. "Elastic Cloud Hosted · Enterprise · Elastic Direct").

Below the chips draw one column per availability zone, each holding node cards that show instance type,
RAM, vCPU and storage. Placement rules:

- **Data nodes:** spread over the sheet's AZ count, one node per zone for a 2-AZ deployment. Node RAM = the
  sheet's "Data node size" row (check it equals total data RAM / AZ count). It differs by configuration: 60 GB in the
  LEX example, 30 GB in Wingspan. Per-node vCPU and storage follow from the node RAM and the Specs ratios, so
  mark them "≈" when you derive them, and never copy the example's "60 GB RAM · 32 vCPU · 1.6 TB" text.
- **Disk BBQ nodes** are not drawn on this slide (they appear only as a cost row on slide 3); say so in the speaker notes.
- **Master:** dedicated masters sit in **3 AZs**, one per zone (total master RAM divided by 3; the third zone
  holds only a master as tiebreaker). The AZ chip then reads "3 (data and Kibana in 2)".
- **Kibana:** split across **2 AZs** (total Kibana RAM divided by 2).
- **ML and coordinating nodes:** if the sheet provisions them, put them in **one AZ only**. Treat the sheet's
  "coordinating" node as the **Integrations / Fleet Server** node and label it that way. If they are zero, show a
  dashed placeholder in AZ 1 saying "ML and Integrations / Fleet Server: not provisioned. If added, 1 AZ only."
- Enterprise Search at zero is simply omitted.

Per-node figures: data-tier RAM, vCPU and storage come from the sheet and Specs. Master and Kibana RAM are given
only as totals, so derive vCPU and storage from the Specs ratios and prefix those with "≈". Do not add a
sentence explaining the "≈" (the user asked for none); mention the derivation in the speaker notes instead.

## Slide 3: Ballpark estimate breakup

- Headline row of three cards: lexical total, "+ Disk BBQ vector search", "= Total per year" (dark card, amber
  figure). The combined total is your sum of the two sheet figures; the sheet does not total them.
- A stacked bar and a table titled "Search line item" with Annual cost and Share of total, shares computed
  against the combined total (one decimal). Rows: lexical data tier (with RAM), data transfer & storage (DTS %),
  Kibana, Disk BBQ data nodes (with RAM), master. Sort by cost descending; on a tie keep the order listed here. RAM in a row label is the total across that component's nodes. Put non-provisioned components
  ($0) in the speaker notes, not in the table, to keep the slide within the page.
- No separate Disk BBQ box and no unit-rate line (price per GB RAM); the user removed both.

## Always

- No "Source:" footer on any slide; sources go nowhere on the slides.
- Speaker notes on every slide: the calculation logic and the derivations, in plain sentences.
- Never put a number on a slide that is not in the sheet or derived from it. Show #N/A as a gap and tell the user.
- Money in USD, annual list price, written as `$62,000`.

## Building the deck

1. Call `create_from_type` with the Slides type (slug `3e9dc3d6-8a10-4143-ac0b-5af4f2b03a61`) and a title like
   "ECH Sizing – <config> (<region>)". Follow the returned instructions for files (`project/deck.json`,
   `project/deck.css`, `project/slides/<id>.html`), sent with `publish_files` in `patch` mode.
2. Start from `assets/deck.css` and the three `assets/slides/example-*.html` files: they hold the approved look
   (Space Grotesk + Inter, navy `#10243A`, off-white `#F6F7F3`, blue `#0B5FD9`, amber `#F2B84B`, teal `#5FC4B8`)
   and the layout classes (`.card`, `.chip`, `.az`, `.n-*`, `.bar`, `table.tight`). Replace every number, SKU and
   name with the new sheet's values; the examples show the LEX / Mumbai case only. Values hard-coded there that
   change per sheet: node RAM / vCPU / storage text, the "10 to 12 ms" note in the sizing speaker notes (a
   LEX-only remark), region and title, cost rows and shares, bar widths (flex values = share %).
3. Slide ids: `sizing`, `architecture`, `estimate`. Index template: `assets/example-deck.json`.
4. Fit check: the canvas is 1920x1080 with 128px margins, so about 790px of height is usable. A column with
   four node cards plus a placeholder (AZ 1) is close to the limit; shorten the placeholder text before
   shrinking fonts, and keep fonts at 24px or more.
5. If the session can look at the rendered artifact, do so before replying; otherwise say it was not rendered.

## Worked example

The LEX / Mumbai deck this skill was built from: AWS ap-south-1, Enterprise, Elastic Direct, 2 AZ.
Lexical $62,000 (data tier $48,000, DTS $8,000, Kibana $4,000, master $2,000) + Disk BBQ $4,000 = $66,000.
Data nodes 2 x aws.es.datahot.c6gd (60 GB RAM, 32 vCPU, 1.6 TB each), master 3 x 1 GB, Kibana 2 x 4 GB.
