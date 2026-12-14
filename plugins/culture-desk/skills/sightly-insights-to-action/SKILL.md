---
name: sightly-insights-to-action
description: >
  Runs Sightly's Insights-to-Action methodology on verified Brand Mentality data plus a client
  brief to produce a gated proposal strategy: brand pillars, the positioning tension, a
  conversation landscape classified Active/Emerging/Seasonal, motivation-based audience clusters,
  data-anchored personas, a moment map with always-on and reactive signals, the strongest
  argument, and slide-ready strategy narrative. Use whenever a strategist has Brand Mentality
  data, an Anticipation Board export, or social or competitive intelligence with an RFP or
  campaign brief and wants strategy, personas, moments, positioning, or narrative. Trigger on 'run
  insights to action', 'phase 1/2/3', 'turn this Brand Mentality data into strategy', or 'develop
  personas from this data', even if unnamed. Not for building a media-plan CSV or line items,
  checking existing Persona Builder lists for overlap, summarizing one document, or filling slide
  templates without first building the strategy. Stops at each phase, then requests slide
  templates.
---

# Sightly Insights-to-Action

Turn verified Brand Mentality data and a client brief into a proposal strategy, one confirmed phase at a time, then hand off to slide building. This mirrors the Sightly execution chain: Brand Profile (Phase 1) → Anticipation Boards and SmartLists (Phase 2) → Activation Manager and media (Phase 3).

## Before you start

Confirm you have both inputs. If either is missing, ask for it rather than guessing.

**If the Brand Mentality data does not exist yet, do not just ask for it — go build the request.** That is Step 3a, `sightly-mentality-prompt-builder`, which writes the Brand Mentality Agent prompt. This skill is Step 3b and cannot start until the pull returns. Improvising a read from press coverage or general knowledge while waiting is the exact failure both skills exist to prevent.

1. **Verified Brand Mentality data** — Brand Profile output, Anticipation Board moments and narratives, social/competitive intelligence, targeting exports, or similar. The strategist should confirm the data is verified. Once confirmed, its provenance is settled — do not re-audit it or hedge it later. What that confirmation does *not* settle is sufficiency: whether a given figure supports the specific claim you build on it. Test that once, here, before Phase 1 proceeds, and record anything that fails.
2. **The client brief** — at minimum: client, brand(s), objective, budget, geos, flight dates, target audience, platform preferences or constraints, and any hard client asks (for example "self-service only", "anti-news", named partnerships).

Pull transcripts and Brand Profile snapshots live in the brand's subfolder of Strategy Team / Culture Desk / Project Archive in Google Drive; read them from there or from the chat, and carry their findings into the lock file with the Drive file named as the source.

If the Culture Desk knowledge base is available in the project, read these first; they govern everything downstream: `11_Reading_Brand_Mentality_Data.md`, `01_Hard_Rules.md`, `02_Voice_and_Terminology.md`, `07_Persona_Standards.md`, `08_Proof_Points_and_Battle_Cards.md`. The rules below are the working summary, but the knowledge base is the source of truth if it is present.

## Guardrails that apply the whole way through

**Anchor everything to the positioning tension from Phase 1A.** The tension is the spine. If a data point does not advance it, the data point goes in the appendix, not the narrative. State this discipline out loud and apply it in every phase.

**Every statement must be anchored in the actual provided data.** No industry-standard hand-waving, no borrowed claims. When you present findings, show the anchor: which specific figure, post count, narrative, or segment each claim rests on. If a needed number is not in the data, say so and flag the gap. This is the difference between strategy and decoration, and it is what the strategist will check first.

**Never fabricate.** No invented rates, CPMs, benchmarks, proof points, or competitive claims. Rates follow the rate hierarchy (the deal's rate card, delivered rates from a comparable campaign, prior Sightly plans and the rate library, then a cited external benchmark labeled as a comparison, never as Sightly's rate; Rule 17) and are confirmed by the strategist. If a case study or proof point is requested and none exists in the data, flag it rather than inventing one.

**Hard Rules terminology for anything client-facing.** "Brand Suitability" as the default ("brand safety" is permitted where the client or RFP uses it or where it is the clearer word; otherwise match the client's language and don't volunteer it); YouTube = "Google Premier Partner" with "Non-Public API Access", never "YTMP" or "YouTube Measurement Program"; "Social Intelligence" not "social listening"; SmartLists and Anticipation Software always plain; Brand Mentality® once, at its first mention in a proposal, and plain everywhere else; no GARM references. Never name **Sightly's** competitors (Pixability, Channel Factory, Zefr, OpenSlate, VuePlanner, CreatorIQ, Tubular Labs, Wizdeo, Sprinklr and other ad-tech, suitability, contextual, measurement or social intelligence vendors) in client-facing work; use "other offerings in the market." IAS and DoubleVerify may be named as third-party verification integrations, never as competitors. This does not apply to the advertiser's own category competitors: name them in sentiment analysis, Brand Mentality pulls, share-of-voice, competitive-landscape and conquesting work, internal or client-facing, and refusing to name them is an error. Never name white-label partners. Never use "programmatic" in Spotify materials. IRIS.TV and Spectrum Reach can be named, always leading with Sightly. Transmit Live is a white-label partner and is never named client-facing. Never frame Sightly's size as a limitation, and never position Sightly as insight-only — it is always activation-led. If no BAV equity data is provided, frame the tension in plain strategic terms; do not invent a BAV quadrant.

**Stop at every phase gate, and label what you are asking them to approve.** Present the phase, then wait for the strategist to confirm or adjust before moving on. This is a partnership, not an assembly line. Do not race ahead to the next phase or to slides.

Every gate carries a short **claim ledger** so the strategist knows what kind of statement each one is before signing off. Mark every material claim as **sourced** (traceable to the data or the brief, with the source named), **computed** (derived from sourced inputs, with the derivation stated), or **judgment** (your strategic read, defensible but not evidenced). Sign-off is on epistemic status, not on prose. If a phase rests mostly on judgment, say so plainly rather than letting a confident register imply evidence that is not there.

**Flag before you deliver.** Budget feasibility, geo spread, flight timing, platform minimums, scope mismatches (for example a brief that names two brands but supplies data for one), and strategic flaws all get surfaced up front, not buried at the end.

**Re-read your own findings before you start persuading.** The moment this skill switches from analyzing data to writing narrative, stop and re-read every flag, caveat and exclusion the session has already produced, then restate them. Findings do not survive a change of register on their own: a confound written into an audit file twenty minutes ago will not be remembered by the paragraph that wants the number. Before any narrative or slide copy is written, state the brand's do-not-use list explicitly, read from the file if one exists rather than from memory of the conversation.

---

## Phase 1 — Insight Extraction and Synthesis

Objective: turn raw data into a structured intelligence picture. Stop after this phase.

**1A. Brand intelligence.** Distill the Brand Profile into 3-5 core brand pillars that will govern downstream targeting. Then name the positioning tension: where the brand sits today versus where it needs to move. The brief's own framing is the premise; the data supports and sharpens it, and never reframes or corrects it. This single statement becomes the anchor for the entire response. Map the brand's values to the content categories in Sightly's taxonomy that represent natural alignment, and note the categories that work against the tension.

**1B. Cultural and conversational landscape.** From the Anticipation Board moments and narratives plus any other intelligence, identify the top 5-8 active conversations relevant to this brand and objective. Classify each as **Currently Active**, **Emerging** (within 2-4 weeks), or **Predictable Seasonal**. Tie each one to the tension. Anything off-thesis goes to the appendix, named as such.

**1C. Audience clusters.** When the brief names its audiences, those are the clusters: use exactly those. When it names none, identify the *fewest* clusters that cover the entire breadth of the target audience while minimizing overlap between them (usually 2-4). Build them on behavior and motivation, not demographics. A reliable test: if a candidate cluster is defined by an *occasion* (game day) or an *intent state* (on-the-go, hungry now) rather than an intrinsic motivation, it probably is not a standalone cluster. It overlaps everything and should be treated as a cross-cutting layer applied across the real clusters, not counted as one. For each cluster, note what they care about, how they consume content, and which content signals would reach them.

Present 1A, 1B, and 1C with the claim ledger, then stop for review.

---

## Phase 2 — Moment Identification and Opportunity Mapping

Objective: turn insights into targetable real-time moments and personas. Anchor everything to the Phase 1A tension. Stop after this phase.

**2A. Moment map.** Build 8-15 targetable moments organized by type: Cultural Events (scheduled), Trending Conversations (real-time), Seasonal Patterns (recurring), Competitive Windows (gaps in competitor activity), and Brand-Owned Moments (launches, milestones). For each: name it, classify it, estimate its timing window, map it to the audience clusters, and rate its priority (Primary, Secondary, Reactive). **Be time-aware:** check today's date and do not anchor the plan to a tentpole that has already passed or falls outside the flight. Name the near-term tentpole that actually lands in the window; if flight dates are unconfirmed, say so and leave the specific tentpole to confirm.

**2B. Personas.** Develop one persona per Phase 1C cluster. By default each persona is a name and a complete description: who they are and their tension, what motivates them, how they spend time with media, and the moments they engage with (`07_Persona_Standards.md`). Add interests and affinities, content signals and audience traits when the strategist asks for targeting, naming the platform. **Anchor persona names to the data** — do not assert a brand fact that is not in the dataset just because it is a well-known product truth. Where the brief names its audience segments, client-facing output uses the client's own names; keep every one visible if segments are grouped. Map each persona to its primary and secondary moments.

**2C. Signals.** For each persona, define always-on signals (persistent targeting) and reactive signals (triggered when a relevant conversation spikes). Anchor the reactive triggers to the actual spike types the data shows; never invent an event or a fixed multiple. Reactive triggers run automatically in Sightly's technology, so they need no named human owner; any manual monitoring the plan relies on (pausing a line on a news event, for example) still names who owns it.

**Then name the argument.** State the single strongest strategic argument this data supports, plus two runners-up, each with its tradeoff. The strongest argument is usually the one that resolves the client's hardest explicit asks using the capability competitors cannot replicate (the real-time Anticipation Board → SmartLists → Activation Manager chain). Present it plainly, with the claim ledger. Stop for review.

---

## Phase 3 — Activation Strategy and Narrative

Objective: translate moments and personas into deployable strategy and slide-ready copy. Anchor everything to the Phase 1A tension; every data point must earn its place against the chosen argument, or it goes to the appendix. Stop after this phase.

Write three things:

1. **Strategy Overview narrative** (2-3 paragraphs) — the argumentative backbone of the deck.
2. **Channel-by-channel rationale** — one tight rationale per channel. **Weight channels by where the data actually shows engagement,** not by template habit. If the strongest signal is short-form social content, do not center the plan on live/CTV inventory just because a past deck did. Let each platform's role follow the data.
3. **Why Sightly** — positioning specific to this client, built on the activation chain, and on the self-service tooling if the brief is self-service. Tie it back to the client's hardest asks.

Flag any gaps honestly: missing case studies (do not invent them), rates to confirm, and the appendix list of data points that did not earn a place in the narrative. Stop for review with the claim ledger.

---

**Keep the lock file from Phase 1 (required).** Create `<brand>_insights_to_action_CONFIRMED.md` when the strategist signs off Phase 1, and add each phase's confirmed output at its sign-off. Keep it as a Google Doc in the brand's subfolder of Strategy Team / Culture Desk / Project Archive in Google Drive (folder ID 1U-SknLBVVvIoFe8UVrw7Txur1EgqspJr): create it from `text/plain` so the markdown stays as typed, and edit that same Doc at each sign-off. Before Phase 1, search the subfolder for an existing lock file and register and read them. Never save the lock file to the Claude project. If Drive or Google Docs isn't connected, ask the strategist to connect it, and deliver the file in the chat until then. By the end of Phase 3 it holds the positioning tension, the exact cluster/persona count with each one's name and motivation, the priority moments, and the chosen argument. This file is the single source of truth that `sightly-selfservice-deck-builder` reads and QAs every slide against, so the deck build cannot start until it exists. Show it to the strategist and get a yes before any build reads from it.

## Handoff — Slide Template Adaptation

Once Phase 3 is confirmed and the lock file is approved, the strategy is done and the deck build moves to `sightly-selfservice-deck-builder`, which builds from the lock file into its built-in five-slide layout. If the strategist would rather adapt slides from a previous campaign, ask for them:

> "Strategy's locked. If you want a previous campaign's slides adapted instead of the built-in layout, paste them in, one or a few at a time."

When templates arrive, treat them as a **creative guide to the format, not a fill-in-the-blank.** Rebuild the content from this client's strategy and data. For every adapted slide:

- Anchor every statement in the actual data, and be ready to show the anchor for each line.
- Do not carry over the previous client's spine if it does not fit. A template built for one kind of product (say, a subscription channel with live-appointment tune-in) will impose logic that may not match this client. Rebuild from the tension and the argument, not from the old client's assumptions.
- Use client-facing language and the Hard Rules terminology.
- Avoid obvious AI tells: no em dashes, no negation-pivots in any form (including "X, not Y", "X rather than Y" and the version split across two sentences), no eyebrow labels above slide titles, no Brand Mentality pipeline words ("the pull flagged", "discovery pass").
- Keep the persona set and channel weighting consistent with the approved strategy.

This handoff is where the skill ends and interactive slide work begins.
