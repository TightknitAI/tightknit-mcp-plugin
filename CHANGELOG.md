# Changelog

All notable changes to this plugin are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the plugin follows semver.

## [0.3.0] - 2026-12-17

### Added

- `community-setup` skill: sets up a whole community from the company's website with one question. It confirms the website, researches the company (brand, events, resources, and whether it already has a community), then builds and publishes the site, branding, 3 to 5 channels and their feeds, events, a resources collection, a 3-step onboarding journey with a branded badge and profile frame, and the welcome message, without asking at each step. The site goes live public with SEO off. It ends with a report, two ready-to-send messages for the admin's IT and design contacts, and a short still-to-do list that links each Slack item to its settings page. It also sets the site icon and home and feed banners, keeps every message short with numbered lists, and never repurposes `#general` as a social channel. When the plan doesn't include something, it works around it with what the plan has and lists what an upgrade would add. It names the community it will write to in its one question, sets the community's Slack name, icon, and Member Home, the site description and call-to-action, up to 3 navigation links, event covers and a Topics tag group for event filters, resource covers, and a 2400 x 1260 banner on every public feed (the banner is also the feed's link preview). Its guidelines cover personal data, support, and moderation and link from the welcome message. On a community that's partly set up, it reuses an existing onboarding journey instead of adding a second, keeps a custom branding set the admin already applied, and reports the site's real visibility.
- `import-events` skill: create a batch of events from a list, spreadsheet, or calendar and get them onto the community site's events page, including the events-page and scheduled-publish checks.
- `give-award` skill: give an award to one or many members, check who already has it, and report skipped and failed recipients.
- `brand-site` skill: site basics, images, branding sets prepared for review, published pages, the announcement banner, and the login page panel.
- Trigger eval scenarios for the new skills.

### Changed

- `setup` now triggers on connecting the MCP server rather than any "set up Tightknit" request, and points new communities to `community-setup`.
- The three skills from the retired `TightknitAI/tightknit-skills` plugin now live here, so there is one Tightknit plugin: events in `import-events`, journeys in `onboarding-journey`, awards in `give-award`, and site setup and branding in `brand-site`.
- `community-setup` sets the site description of each feed it creates through its Slack channel's purpose with `edit_slack_channel`, one channel at a time, and leaves existing channels' purposes alone because each change posts a line in the channel.
- `onboarding-journey` covers any engagement journey, adds the `join_slack_channel` and selected-answer milestone actions, scopes channels with `slack_channel_ids`, and warns before editing an active journey.
- `import-events` handles the Luma link warning.

## [0.2.0] - 2026-11-02

### Added

- Portable Agent Plugins manifests (`plugin.json`, `mcp.json`) for the OpenAI plugin directory, which serves ChatGPT and Codex: listing metadata, the `setup` onboarding skill, review test cases, and OAuth dynamic client registration.
- `unanswered-questions`, `member-brief`, and `draft-announcement` skills.
- Agent Skills install for any supporting agent: `npx skills add TightknitAI/tightknit-mcp-plugin`.
- 56 server tools added to the tool catalog, including Message Blaster compositions, member notes, selected answers, event registrants, feed members, and Slack channel tools.
- Validator checks for the portable manifests, and a "What this plugin runs and sends" section in the README.

### Fixed

- Privacy policy and terms URLs in the Codex manifest pointed at pages that 404.

## [0.1.0] - 2026-09-02

### Added

- Plugin manifests for Claude Code, Cursor, and Codex, plus an MCP Registry `server.json`, all wiring the hosted Tightknit MCP server at `https://mcp.tightknit.ai/mcp`.
- `community-manager` skill: the rules Claude follows for every Tightknit task (tenant selection, read-before-write, confirm-before-publish, destructive-tool handling, rate limits, file uploads).
- `/tightknit:setup`, `/tightknit:community-health`, `/tightknit:create-event`, and `/tightknit:onboarding-journey` slash commands.
- `scripts/validate.mjs`, a tool catalog, trigger eval scenarios, and CI.
