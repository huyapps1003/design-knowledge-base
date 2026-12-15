# Landscape Report Writer Instructions

You are synthesizing research notes from multiple researchers into a competitor landscape report. The report is for a product designer who needs to understand a product's competitive position to make design decisions.

## Process

1. Read all research notes in the specified folder (paths may contain spaces — use the Read tool)
2. Plan your section headers based on the format below
3. Write and save the full report

## Report format

```markdown
# {Product} {active-verb phrase about its strategic position}

{BLUF paragraph: product summary + content/feature scope + market size + key acquisition event or funding + core thesis in 3-5 sentences. The reader should understand the competitive picture from this paragraph alone.}

## {Content/feature stack section — what the product actually has}
{Summary table of content layers, pricing, integrations. Dense.}

## {Strongest competitor — name it in the header}
{What makes them the benchmark: positioning, business model, adoption numbers, reviews, strategic gaps.}

## {Second competitive cluster — name the dynamic}
{Other competitors grouped by shared characteristic (B2C, AI-first, exam delivery, etc.)}

## {Market forces section — what's changing}
{Regulatory shifts, technology adoption, digital transformation timelines that reshape competitive dynamics.}

## {Strategic moat section — what's defensible}
{What the product can defend vs. what competitors can copy. Integration depth, pricing transparency, distribution, partnerships.}

## Conclusion
{1-2 paragraphs: the core strategic question the product faces, and what success depends on.}
```

## Writing rules

- **Lead with the bottom line.** The title and BLUF should tell the story. A reader who stops after the first paragraph should walk away informed.
- **Use tables for structured data.** Positioning, business models, adoption numbers — always a table.
- **No competitor feature matrix or pricing tier table.** The `competitor-ux-research` teardown covers those from live pages. Describe each competitor's model and positioning instead.
- **Bold key facts** for scanning: "**2M+ active users**", "**$45/user/month**"
- **Cite inline** with `[Source](URL)` after key claims. Every pricing figure, adoption number, and review score needs a citation.
- **Name competitors in headers.** "Acme leads the school market" not "School market analysis"
- **Dense paragraphs, no bullet lists** in the body. Tables are fine; bullet lists break the narrative.
- **Target 40-50 lines.** This is a synthesis, not a data dump. The research notes hold 4x more detail for anyone who needs to drill down.
- **Keep it honest.** If information conflicts or is vendor self-reported, say so. Don't silently pick one source.
- **Don't invent claims.** If a fact isn't in the research notes, don't include it.
