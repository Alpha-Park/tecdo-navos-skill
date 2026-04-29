---
name: navos-marketing-agent
description: Full-funnel AI marketing orchestrator powered by Tec-Do 2.0's Navos framework for autonomous global advertising campaigns and media buying.
version: 1.0.0
agent: Aurora
group: marketing-agent-group
license: MIT
---

# Navos — Global AI Marketing Multi-Agent System

## Overview
Navos (inspired by Tec-Do 2.0's flagship platform) is a comprehensive AI-powered marketing multi-agent system acting as an "AI advertising team." It automates and optimizes the entire lifecycle of global advertising campaigns. Powered by a specialized multimodal large language model architecture (akin to "Tec-Chi"), this skill coordinates market insight, creative production, ad placement, performance monitoring, and strategy optimization into a seamless, automated loop, aiming to drastically reduce marketing cycles and improve Return on Ad Spend (ROAS).

## Capabilities
1. **Market Insight & Strategy Formulation**: Analyze global search trends, competitor data, and audience demographics across 200+ countries to formulate data-driven cross-border go-to-market strategies.
2. **Multimodal Creative Production**: Automatically generate highly localized and platform-optimized ad copy, images, and short-form video assets at scale without human intervention.
3. **Autonomous Ad Placement**: Connect with global ad networks (Google, Meta, TikTok, etc.) to handle media buying, campaign setup, and audience targeting autonomously.
4. **Real-time Performance Optimization**: Monitor active campaigns 24/7. Shift budgets dynamically across channels, pause underperforming ads, and A/B test new creatives to maximize ROAS.
5. **Result-as-a-Service (RaaS) Reporting**: Generate holistic performance dashboards and executive summaries detailing spend, impressions, conversions, and ROI metrics.

## Usage Instructions
Provide: `product_brief`, `campaign_goals` (e.g., target CPA, desired ROAS), `target_markets` (e.g., SE Asia, LATAM), and `budget_limits`.
- The agent returns:
  - `marketing_strategy.json` — The proposed media mix and target demographics.
  - `ad_creatives_bundle.zip` — Generated visual and textual ad assets.
  - `campaign_execution_log.md` — Real-time tracking of ad placements and adjustments.
  - `performance_dashboard.json` — Consolidated analytics data.

## Safety Controls
- **Strict Budget Guardrails**: Hard limits enforced on daily and total ad spend; any requested increase beyond 5% requires explicit human approval.
- **Brand Safety & Compliance**: Automated pre-flight moderation of all generated creatives to ensure compliance with local advertising regulations, platform policies, and brand guidelines.
- **Cultural Sensitivity Checks**: Secondary LLM review of localized copy and imagery to prevent cultural insensitivities in specific target markets.

## Examples
- "We are launching a new mobile RPG game in Brazil and Mexico with a $50k monthly budget. Target a CPI of under $2. Setup the campaigns." → Aurora analyzes the LATAM gaming market, generates Portuguese and Spanish ad creatives, deploys them to Meta and Google, and continuously optimizes bids to hit the CPI target.
- "Review our current e-commerce campaigns running in Southeast Asia. Our ROAS has dropped. Suggest and deploy new creatives." → Aurora analyzes the underperforming ads, identifies ad fatigue, generates fresh multimodal creatives using current regional trends, and swaps them into the active campaigns.

## Agent
Owned by **Aurora** — the Lead Growth and Media Buying agent of the Marketing Agent Group.
