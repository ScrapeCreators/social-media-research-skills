# Social Media Research Skills for AI Agents

Practical AI agent skills for social media research, powered by [ScrapeCreators](https://scrapecreators.com).

These skills help agents find outlier posts, mine comments, summarize transcripts, tear down competitors, analyze ad libraries, and turn public social data into useful business artifacts.

## From research to publishing

Use these research outputs as inputs to an approval-first publishing workflow
with [BulkPublish](https://github.com/azeemkafridi/bulkpublish-api). Its
[social media content skills](https://github.com/azeemkafridi/bulkpublish-api/tree/main/skills/social-media-content-skills)
handle platform adaptation, review, scheduling, and publishing; see the
[BulkPublish API docs](https://app.bulkpublish.com/docs) for the integration.

This is not just endpoint routing. The goal is to give your AI agent complete research workflows it can run across TikTok, Instagram, YouTube, Reddit, X/Twitter, LinkedIn, Facebook, Threads, Bluesky, Pinterest, Rumble, ad libraries, and more.

## Install

```bash
npx skills add ScrapeCreators/social-media-research-skills
```

Works with Claude Code, Cursor, OpenAI Codex, GitHub Copilot, Gemini CLI, Windsurf, VS Code, and other agents that support the [Agent Skills spec](https://agentskills.io).

## Setup

Set your ScrapeCreators API key:

```bash
export SCRAPECREATORS_API_KEY=sk_...
```

Get a key at [scrapecreators.com](https://scrapecreators.com).

## Available Skills

| Skill | Use it when you want to... | Output |
|---|---|---|
| [`outlier-post-finder`](skills/outlier-post-finder/) | Find posts, reels, shorts, tweets, or videos that beat a creator's baseline | Outlier table, repeatable patterns, hooks to steal |
| [`transcript-intelligence`](skills/transcript-intelligence/) | Analyze video transcripts from TikTok, Instagram, YouTube, Facebook, X, LinkedIn, Rumble, or Reddit | Summary, hooks, claims, quotes, content atoms |
| [`comment-mining`](skills/comment-mining/) | Mine comments for questions, objections, pain points, product ideas, and audience language | VOC report, themes, quotes, content ideas |
| [`competitor-social-research`](skills/competitor-social-research/) | Compare competitors' social strategy and find what is working | Competitor brief, content pillars, gaps, recommendations |
| [`ad-library-teardown`](skills/ad-library-teardown/) | Analyze active Meta, Google, and LinkedIn ads | Messaging angles, hooks, CTAs, offers, test ideas |
| [`trend-discovery`](skills/trend-discovery/) | Find trending topics, hashtags, sounds, posts, and short-form formats in a niche | Trend brief, evidence table, suggested content angles |
| [`influencer-prospecting`](skills/influencer-prospecting/) | Build creator or influencer prospect lists from public social data | Prospect CSV/table, fit score, outreach notes |
| [`audience-research`](skills/audience-research/) | Evaluate creator or brand audience fit from public profile and demographic signals | Audience-fit report, market/country notes, confidence labels |
| [`social-listening-brief`](skills/social-listening-brief/) | Research what people are saying about a brand, topic, product category, or niche | Multi-source brief, themes, cited examples, sentiment caveats |
| [`product-demand-research`](skills/product-demand-research/) | Validate product ideas and find pain points from social posts, comments, and Reddit | Demand signals, pains, objections, exact language, ideas |
| [`creator-profile-teardown`](skills/creator-profile-teardown/) | Analyze why a creator or brand account works and what to copy | Positioning teardown, content pillars, outliers, playbook |
| [`content-repurposing`](skills/content-repurposing/) | Turn social videos, transcripts, and posts into reusable content assets | LinkedIn posts, X threads, scripts, newsletter/blog ideas |
| [`scrapecreators-api`](skills/scrapecreators-api/) | Route a raw scraping/fetching request to the right ScrapeCreators endpoint | API calls, endpoint references, pagination guidance |

## Example Prompts

```text
Find the outlier posts for @starterstory on YouTube Shorts from the latest page of videos.
```

```text
Analyze the transcripts from these 12 TikToks and pull out the best hooks, claims, and reusable content angles.
```

```text
Mine the comments on this viral Instagram Reel. I want objections, questions, buying intent, and exact audience language.
```

```text
Compare these five brands on TikTok and Instagram. What formats and topics are working for each one?
```

```text
Tear down the active Facebook, Google, and LinkedIn ads for this competitor. Give me hooks, offers, CTAs, and what to test.
```

## How the Skills Work Together

```text
scrapecreators-api
        │
        ▼
social research workflows
 ├─ outlier-post-finder
 ├─ transcript-intelligence
 ├─ comment-mining
 ├─ competitor-social-research
 ├─ ad-library-teardown
 ├─ trend-discovery
 ├─ influencer-prospecting
 ├─ audience-research
 ├─ social-listening-brief
 ├─ product-demand-research
 ├─ creator-profile-teardown
 └─ content-repurposing
```

The workflow skills should use `scrapecreators-api` as the data layer when they need endpoint details. Each workflow produces a useful artifact, not just raw JSON.

## Design Principles

1. **Workflow-first, API-second** — users ask for a business outcome, not an endpoint.
2. **Public-data only** — ScrapeCreators extracts public social data. Do not promise logged-in/private data.
3. **Cited outputs** — include source URLs for posts, videos, ads, and comments whenever possible.
4. **Baseline-aware analysis** — judge performance against a creator's own normal performance, not only raw vanity metrics.
5. **Exact language matters** — preserve useful comments, hooks, captions, and transcript quotes verbatim.
6. **Keep outputs actionable** — end with patterns, recommendations, test ideas, or a CSV when useful.

## Direct API, Transcript & MCP Links

Need to call the underlying public social data endpoints directly from your app, script, or AI agent?

- **CLI & MCP Server:** [`ScrapeCreators/scrapecreators-cli`](https://github.com/ScrapeCreators/scrapecreators-cli) (`npm install -g @scrapecreators/cli`)
- **Official TypeScript SDK:** [`ScrapeCreators/scrapecreators-sdk-typescript`](https://github.com/ScrapeCreators/scrapecreators-sdk-typescript)
- **Platform Scraping APIs:** [TikTok Scraper API](https://scrapecreators.com/tiktok-api) | [Instagram Scraper API](https://scrapecreators.com/instagram-api) | [YouTube Scraper & Transcript API](https://scrapecreators.com/youtube-api) | [Reddit Scraper API](https://scrapecreators.com/reddit-api) | [Twitter / X Scraper API](https://scrapecreators.com/twitter-api) | [Meta Ad Library API](https://scrapecreators.com/facebookAdLibrary-api)
- **Video Transcript APIs:** [YouTube Transcript API](https://scrapecreators.com/youtube-transcript-api) | [TikTok Transcript API](https://scrapecreators.com/tiktok-transcript-api) | [Instagram Transcript API](https://scrapecreators.com/instagram-transcript-api)
- **Creator & Influencer Data:** [Instagram Profile API](https://scrapecreators.com/instagram-profile-api) | [TikTok Profile API](https://scrapecreators.com/tiktok-profile-api) | [Free Public Tools](https://scrapecreators.com/free-tools)

## Links

- [ScrapeCreators](https://scrapecreators.com)
- [API Documentation](https://docs.scrapecreators.com)
- [MCP Integration](https://docs.scrapecreators.com/integrations/mcp)
- [Agent Skill Docs](https://docs.scrapecreators.com/integrations/agent-skill)
