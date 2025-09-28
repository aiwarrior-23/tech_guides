# Basic Data Structures in pandas: Building the Ultimate Cricket Scorebook

When a cricket analyst opens pandas, the first goal is to shape raw match notes into tidy scorebooks. Series objects behave like player stat cards, DataFrames resemble full innings sheets, and Index objects keep everything lined up over overs and squads.

This chapter shows how to:

- Spin up Series/DataFrames that mirror real cricket scenarios.
- Peek at the data to ensure nobody is mislabelled or missing.
- Slice and dice the scorebook by batter, bowler, or over.
- Patch gaps introduced by rain delays or partial feeds.
- Run quick calculations—strike rates, economy, partnerships—without breaking sweat.
- Combine multiple feeds (think live tracker + official scorer) into one clean table.
- Reshape summaries for commentators, coaches, or broadcasters.
- Handle time-based data like over-by-over run rate or session timings.
- Work with categories (batting positions, venues) for consistent reporting.
- Sketch charts straight from pandas when you need a quick pitch-side visual.
- Import/export the curated data for teammates and dashboards.
- Avoid common pitfalls that trip up new analysts during a tense chase.

Throughout the tutorials we keep a single `DataFrame` named `innings` as our anchor. Each section invites you to try the snippets, tweak the numbers, and confirm the scorecard looks exactly how a commentary box expects.
