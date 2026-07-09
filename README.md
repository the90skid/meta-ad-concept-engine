# Meta Ad Concept Engine

A Claude Cowork skill that reads your competitors' Meta ads every Monday and suggests new ad concepts grounded in your brand.

Every week it:

1. Audits your own Meta ad account (what's running, what's fatiguing, which concepts you cover)
2. Scrapes each competitor's top ads from the Facebook Ad Library (ranked by impressions) via Apify
3. Writes a summary of each competitor
4. Writes category findings (what everyone does, what only one brand does, which intersections are empty)
5. Suggests N test-ready ad concepts, grounded in YOUR brand context, YOUR running ads, and this week's findings

An ad concept = persona x angle x offer x format. The system finds proven intersections nobody is testing yet, including you.

## Requirements

- Claude Cowork (desktop app)
- Apify connector (uses the curious_coder/facebook-ads-library-scraper actor, ~$0.75 per 1,000 ads)
- Meta Ads connector (for auditing your own account)

## Install

**Step 1** - Download the skill file: [weekly-ad-concept-engine.skill](https://github.com/the90skid/meta-ad-concept-engine/raw/main/weekly-ad-concept-engine.skill)

**Step 2** - Add it to Claude Cowork (open the file, hit Save skill)

**Step 3** - Ask Claude: "Set up my concept-engine folder using the weekly-ad-concept-engine skill."

It creates a concept-engine folder in your workspace with config.md, brand-context.md, and a memos folder.

**Step 4** - Fill in brand-context.md. Do not skip. Your products, USP, the personas who actually buy, offers you run and will never run, claims you can't make. The skill refuses to run if this file is empty. Every suggestion must cite a fact from this file plus competitor evidence, or it gets cut.

**Step 5** - Add 3-5 competitor Facebook page URLs in config.md.

**Step 6** - Create the scheduled task (Claude Cowork -> Scheduled -> New Task). The Name, Description, and Prompt ship inside the skill's templates folder. Frequency: Weekly, Monday, 7:00 AM. Hit Run Now once to seed your first memo.

## Tunables (edit in the task prompt)

- Ads per competitor: default 20. Spending $100k/mo? Raise to 50.
- Concepts to suggest: default 10. Rule of thumb: 1 concept per $1,000 of monthly ad spend.

## Notes

- The Ad Library sorts by impressions: a competitor's top ads are where their budget actually went.
- Some pages return "private" to the scraper. Use an Ad Library keyword-search URL for that brand instead.
- Catalog/DCO ads have no real copy; the skill tags them low-confidence instead of guessing.
- Week 2 onward, the memo reports what changed: new ads, killed ads, concepts being scaled.

Built by [DTC Daily](https://www.dtcdailynews.com/) - AI Launch Codes
