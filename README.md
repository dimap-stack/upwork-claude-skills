# GigRadar Upwork Kit

Free Claude skills that help you win more work on Upwork. Built by GigRadar from data across 3,000+ agencies and 6M+ proposals, on the platform since 2021.

The kit is one plugin with four skills:

| Skill | What it does |
|---|---|
| **Proposal drafter** | Paste a job. Get a short proposal in your voice that proves you read the post. You review and send. |
| **Writing grader** | Paste a proposal or cover letter. It grades the draft, names each weak line and why it hurts, and gives you the fix. |
| **Chat scripts** | Paste a client thread. It writes the reply that moves the chat to a call, plus follow-ups that earn a reply. |
| **Account safety** | Keep your account safe from automatic bans, and get a step by step appeal if you are suspended. |

Every skill drafts and coaches. You always review and send. Nothing here messages a client, submits a bid, or logs into your account.

## Install in Claude Code

Works in the Claude Code CLI, the desktop app, and the VS Code extension.

```
/plugin marketplace add dimap-stack/upwork-claude-skills
/plugin install upwork-kit@gigradar
```

Then just talk to Claude. Paste a job and ask for a proposal. Paste your cover letter and ask it to grade it. The right skill fires on its own.

To update later:

```
/plugin marketplace update gigradar
```

## Install on claude.ai

claude.ai does not use plugins, so add the skills one at a time.

1. Download the skill files you want:
   - [upwork-proposal-drafter.skill](https://gigradar.io/events/webinar-bonuses/assets/upwork-proposal-drafter.skill)
   - [upwork-writing-grader.skill](https://gigradar.io/events/webinar-bonuses/assets/upwork-writing-grader.skill)
   - [upwork-chat-scripts.skill](https://gigradar.io/events/webinar-bonuses/assets/upwork-chat-scripts.skill)
   - [upwork-account-safety.skill](https://gigradar.io/events/webinar-bonuses/assets/upwork-account-safety.skill)
2. In claude.ai, open **Settings → Capabilities → Skills**.
3. Upload each `.skill` file.
4. Start a chat and paste a job or a proposal. The skill runs.

## What is inside

```
.claude-plugin/marketplace.json   the catalog Claude Code reads
plugins/upwork-kit/               the plugin
  .claude-plugin/plugin.json      the plugin manifest
  skills/                         the four skills, each with its own references and examples
```

## About GigRadar

GigRadar has tracked Upwork since 2021. That history is the richest market dataset on the platform: jobs, reply rates, categories, and client behavior. These skills put a slice of it in your hands, for free.

See how the full product works at [gigradar.io](https://gigradar.io).
