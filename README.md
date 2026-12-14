[Français](README.fr.md)

# Slack review

A Claude Code plugin that follows a Slack workspace (community, club, network) for you. Every morning, Claude reads new messages and revived threads, keeps only what matters to your projects, and puts it on a private page on claude.ai:

- you are mentioned or someone replies to you;
- a question where you are the expert, a demo request, a call for speakers;
- a member whose need matches your business;
- a video call or a meetup in your city;
- a useful tool or resource.

For each item you click "Useful" or "Not for me", with a note if you like. The next run reads your choices and adjusts.

Claude only **reads** Slack: it posts and reacts to nothing. When a reply would help, it suggests one and you send it.

**Language:** English or French, chosen at setup: questions, profile, review page and summaries. The skill's internal instructions are written in French.

Built by [Crystal Trois](https://crystal-trois.com), an AI transformation advisory firm working with investment funds, business leaders and executive committees.

Our other work:

- [Ideat-IA](https://ideat-ia.com): decision support from a panel of experts played by several AI models
- [Partie Adverse](https://partie-adverse.com): prepares an out-of-court settlement, with AI models confronting both sides of a dispute
- [Accessibility Sentinel](https://accessibility-sentinel.com): digital accessibility research and audits (RGAA and WCAG)
- [Tradeshow Video Player](https://video-player.crystal-trois.com): stand-alone video player for trade shows, museums and lobbies
- [Listen AI Pro](https://listen-ai-pro.com): meeting transcription with the AI of your choice

## Requirements

- The **Claude desktop app** (Code tab) or Claude Code, with a claude.ai subscription.
- The claude.ai **Slack connector** connected to the workspace: claude.ai, Settings > Connectors > Slack.

## Install

```bash
claude plugin marketplace add Crystal-Trois/revue-slack
```

```bash
claude plugin install revue-slack@revue-slack
```

Then open a new session in the Code tab and write:

> Set up the Slack review

Claude asks a few questions (your projects, your interests, the time of the run), then creates:

- your profile in `~/.revue-slack/<workspace>/` (`INTERETS.md` and `config.json`), on your machine only;
- your private review page on claude.ai;
- the scheduled task that runs the review every morning.

## Day to day

- Scheduled tasks run while the Claude app is open; a missed run starts at next launch.
- To change your interests, edit `~/.revue-slack/<workspace>/INTERETS.md` or ask Claude.
- A day with nothing for you gives an empty page: the filter favors quality.
- On a free Slack plan, history is limited to 90 days.

## Update

```bash
claude plugin marketplace update revue-slack
```

```bash
claude plugin update revue-slack@revue-slack
```

Your data (`~/.revue-slack/`) and your page are not touched.

## Privacy

The plugin contains no personal data. Your profile stays on your computer; selected items are stored in the database of your claude.ai page, visible to you only unless you share it. Members' emails and phone numbers are never copied.

## License

[MIT](LICENSE)
