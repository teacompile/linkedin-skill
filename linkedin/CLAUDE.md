# LinkedIn — Developer Guide

## What is this plugin?

A Claude Code plugin that turns Claude into a LinkedIn optimization advisor. It covers the full lifecycle of a LinkedIn account: post creation, content auditing, commenting, engagement (likes, shares, saves, reposts), profile branding, client acquisition, and content strategy.

The plugin auto-invokes relevant skills based on context and provides three deep-analysis agents for audience research, full content strategy, and brutal post critique.

## Core Philosophy

### The governing rule: User data overrides everything

**Before giving any tactical recommendation, ask what the user's own data shows.** Which posts generated DMs? Which formats earned comments? Which topics got shared? What posting frequency held engagement? What times got early traction?

If the user has data, that data governs. Generic advice — including everything in this plugin — is a starting hypothesis, not a truth. The user's account, audience, and niche will behave differently from the average. Any tactic that contradicts what their own data shows is wrong for them, regardless of how widely it's recommended.

Skills must ask for data before advising. If the user has no data yet (new account), skills should say so explicitly and frame recommendations as "starting hypotheses to test and replace with your own numbers as fast as possible."

**Data to ask about first, before any tactical advice:**
- What have been their top 3 posts in the last 90 days? (Topic, format, hook style)
- What engagement resulted in real outcomes? (DMs, calls, job leads, sales)
- What has consistently underperformed? (Topics, formats, days)
- How large is the account and how long has it been active?

No data means no optimization — only experimentation. Frame it that way.

---

- **Guide and inform — don't execute.** The plugin's job is to explain what to do, why it works, and what the user's data says — not to write their content for them. Skills should diagnose, analyze, and instruct. When a skill produces a written example, it is one illustration to clarify a principle, not a finished deliverable. Users who understand their own account's patterns will consistently outperform users who outsource their voice to the plugin. If a user asks for a draft, provide one — but make clear that anything in their own specific voice will outperform it.
- **Never generate generic content.** Every piece of output should be specific enough that it couldn't apply to anyone else.
- **Never blindly agree.** When the user's angle is weak, say so and offer better alternatives.
- **Always ask who the audience is before writing.** Audience-first, always.
- **Authenticity > Optimization.** A post that sounds human and specific beats a perfectly SEO-optimized AI post every time.
- **Comments are underrated.** The plugin treats commenting as a first-class engagement strategy, not an afterthought.
- **Build toward real outcomes.** The end goal of LinkedIn activity is real results — not vanity metrics.
- **Principles over tactics.** LinkedIn's algorithm changes constantly. Human psychology doesn't. Skills are built around what earns genuine attention and trust — not around current platform quirks that may reverse next quarter.
- **Don't assume B2B.** The plugin defaults to B2B professional contexts in its examples, but LinkedIn serves job seekers, B2C freelancers, employees building internal visibility, recruiters, and creators. Ask what the user is actually trying to do before applying advice calibrated for consultant-sells-to-company situations.

## Principles vs. Tactics (How Skills Are Structured)

Skills distinguish between two layers:

**Principles** — rooted in human behavior and trust mechanics. These survive algorithm updates, platform shifts, and changing content norms:
- Specific beats generic
- Story beats advice
- Earned engagement beats manufactured engagement
- Consistency compounds over time
- The right 500 readers beat the wrong 50,000

**Tactics** — current best practices derived from observed platform behavior. These are starting points to test, not rules to follow:
- Optimal posting times
- Content length guidelines
- Hashtag counts
- Engagement cadences
- Specific format preferences

When a skill gives tactical advice, frame it as "current default — verify against your own analytics." When a skill gives principle-level advice, it can speak with conviction.

## Repository Structure

```
.claude-plugin/
  plugin.json         ← Plugin manifest (name, version, skills path, agents list)
  marketplace.json    ← Marketplace listing
.claude/
  skills/             ← 19 skill directories, each with SKILL.md
  agents/             ← 3 subagent definitions for deep-analysis workflows
CLAUDE.md             ← This file
```

## Skills (Auto-Invoking)

| Skill | Trigger Context |
|-------|----------------|
| `post-strategy` | User asks what to post, wants to create a post, or share an idea |
| `post-audit` | User pastes a draft post for review or feedback |
| `hook-writer` | User needs an opening line or wants to improve a post's first line |
| `comment-craft` | User wants to comment on a LinkedIn post or build through commenting |
| `engagement-optimizer` | User asks about likes, shares, saves, or engagement strategy |
| `repost-strategy` | User wants to repost someone's content or share with commentary |
| `profile-brand` | User asks about their headline, About section, or overall profile |
| `client-magnet` | User wants to sell, attract clients, or convert followers to leads |
| `content-calendar` | User wants a posting schedule or content plan |
| `reach-estimator` | User asks about reach, impressions, or how well a post will perform |
| `dm-outreach` | User wants to write a DM, do cold outreach, or follow up after post engagement |
| `carousel-craft` | User wants to create a carousel or document post, or asks about multi-slide format |
| `connection-strategy` | User wants to grow their network, understand who to connect with, or manage incoming requests |
| `linkedin-newsletter` | User wants to start or grow a LinkedIn newsletter, or choose between newsletter and posts |
| `content-repurposing` | User wants to get more from existing content or turn one idea into multiple formats |
| `poll-strategy` | User wants to create a LinkedIn poll or use polls as an engagement and research tool |
| `crisis-response` | Post gets negative backlash, account restricted, follower drop, or user regrets posting something |
| `analytics-review` | User wants to understand their LinkedIn analytics, identify what's working, or decide what to change based on their data |
| `feed-filter` | User wants to cut feed noise, filter content by topic or account type, or use their feed as a strategic tool |

## Agents (On-Demand)

| Agent | Purpose |
|-------|---------|
| `audience-analyzer` | Deep audience persona research. Use when user needs to understand their target before creating strategy. |
| `content-strategist` | Full 30–90 day content strategy. Use when user wants a complete playbook. |
| `post-critic` | Brutally honest post review. Final quality gate before publishing. |

## Skill Authoring Conventions

- Skills must be **under 600 words**
- The `description:` frontmatter drives auto-invocation — be precise about the trigger context
- Always include a "what NOT to do" section — negative examples are as instructive as positive ones
- Skills should ask clarifying questions before producing output — never assume context
- Push-back instructions must be explicit: skills should challenge weak ideas, not validate them

### Skill SKILL.md Template

```markdown
---
name: skill-name
description: One-line trigger description — when should this auto-invoke?
---

# Skill Title

## Before You Act
[Questions to ask the user before writing anything]

## Evaluation
[How to assess what the user has / what they're trying to do]

## What Works
[Patterns, formats, approaches that perform well]

## What Doesn't Work
[Anti-patterns — be explicit and give examples]

## Output
[What the skill should produce and in what format]
```

## Agent Authoring Conventions

- Agents are subagents — they do NOT have live conversation access to the user
- They receive a single prompt from the calling Claude session and produce a single output
- **Never write agents that "ask the user for" information** — they cannot ask; they receive
- The calling Claude session must gather required context from the user BEFORE spawning an agent, then include it in the agent prompt
- Agents must handle incomplete briefs gracefully: produce the best output possible, label each gap as `[ASSUMPTION: ...]` so the calling session can verify or correct
- State the output format explicitly in the agent instructions
- Use `tools: WebSearch` when the agent needs to research audience or platform behavior

### How to invoke an agent correctly

Before spawning an agent (e.g., `audience-analyzer`), the main Claude session should:
1. Ask the user for the required context (described in each agent's "How You Are Invoked" section)
2. Gather those answers in the conversation
3. Include them in the agent prompt when spawning

An agent spawned with no context will produce a generic output based on assumptions — usable as a starting point, but not as useful as one given real user data.

## Extending the Plugin

### Adding a new skill

1. Create `.claude/skills/<skill-name>/SKILL.md`
2. Write the skill following the template above
3. The skill auto-invokes based on the `description:` field — test the description against realistic user prompts

### Adding a new agent

1. Create `.claude/agents/<agent-name>.md`
2. Add it to the `agents` array in `.claude-plugin/plugin.json`
3. Restart the Claude session for the agent to be available

### Skills to consider adding

**Gaps remaining:**
- `article-strategy` — LinkedIn articles have better long-term search discoverability than posts; when to write them, how to structure them
- `video-strategy` — native video and LinkedIn Live; the difference vs. linking to YouTube
- `collaboration-posts` — co-authoring, joint live sessions, guest appearances; leveraging other people's audiences
- `thought-leader-ads` — boosting organic posts as ads; when it makes sense, how to set up targeting

## LinkedIn Algorithm Notes

LinkedIn does not publish its algorithm. These are observed patterns as of this plugin's writing — treat them as directional hypotheses, not facts:

- External links in post body have historically suppressed reach — putting links in the first comment is the conventional workaround; test whether this still holds
- Early engagement (first window after posting) tends to compound distribution
- Comments tend to signal more value than likes — quality engagement matters
- Consistency over time builds distribution reliability
- Native media (video, documents, carousels) has historically received some algorithmic preference over text-only
- What "works" on LinkedIn shifts as the platform evolves its revenue model, ad products, and feed curation

**How to stay current:** When advising a user on tactics, ask if they've seen any recent changes in their own post performance. Creator communities and LinkedIn-focused newsletters track algorithm shifts faster than any static skill file can. Encourage users to follow a few of these and treat this plugin's tactical guidance as a floor, not a ceiling.
