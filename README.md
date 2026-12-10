# AI Tooltip design skills: 4 free skills that make AI a better designer

Four skills that teach your AI to design with intention, instead of falling back on the same generic, templated look every time. They're from the video [I Made AI Good At Design. Yes, Actually!](https://www.youtube.com/watch?v=k0crr9fqh-8)

They don't impose a style. If your project has a brand skill, a brand brief or a brand kit, they follow it.

Made by Jad at [AI Tooltip](https://aitooltip.com). **[Read the full guide →](https://aitooltip.com/ai-skills)**

## The skills

| Skill | What it does | Use it for |
|---|---|---|
| `no-slop` | Questions the defaults AI reaches for (centered heroes, card grids, gradient blobs, an icon on every heading) so every design choice has a reason. | Anything designed: websites, interfaces, social posts, slides, print, motion |
| `ui-ux` | Designs and reviews interfaces with as much UX work as the risk calls for: flows, states, accessibility (WCAG 2.2 AA) and a look of their own. | Websites, web apps, mobile apps, dashboards, onboarding, forms |
| `website-ui` | Builds a page around its goal and one clear action, with web-specific structure, navigation and behavior. | Landing pages, marketing sites, customer-facing pages |
| `vector-design` | Starts from a concept, builds clean editable SVG, then renders and checks it at real sizes before calling it done. | Logos, icons, diagrams, illustrations |

They work together: `ui-ux` hands the full anti-template check to `no-slop`, and `vector-design` uses it for visual direction.

## Install

Install them per project, not in your Claude account, so another project never pulls in skills it doesn't need.

### The easy way: paste the link

Open your project's folder in Claude Code and send:

> Install the skills from https://github.com/AiTooltip/ai-tooltip-design-skills into this project.

Then start a new session so the skills load.

### Or install them yourself

1. Download [ai-tooltip-design-skills.zip](https://github.com/AiTooltip/ai-tooltip-design-skills/raw/main/ai-tooltip-design-skills.zip) and unzip it, or clone this repo.
2. Put the `ai-tooltip-design-skills` folder inside your project's folder.
3. In your project's folder, run:

   ```bash
   mkdir -p .claude/skills && cp -R ai-tooltip-design-skills/* .claude/skills/
   ```

4. Start a new session so the skills load.

In the video I use them in Codex, in the ChatGPT desktop app. They're plain `SKILL.md` files, so any AI tool that supports skills can use them.

## Use it

You don't need to call them by name. Ask for the work and the right skill joins in:

- "Design a landing page for my app" → `website-ui` and `no-slop`
- "Make an SVG logo for a calm journaling app" → `vector-design`
- "Review the sign-up flow of my app" → `ui-ux`

Or call one directly in Claude Code: `/no-slop review this page`.

## The full system from the video

In the video these skills sit inside a bigger folder: a core brand interview, a skill builder that writes skills for your own brand, and a skill refiner that improves them from your feedback. That whole system is in **[ai-design-skills](https://github.com/AiTooltip/ai-design-skills)**.

## About

Made by **Jad** at **AI Tooltip**.

- Guide for these skills: [aitooltip.com/ai-skills](https://aitooltip.com/ai-skills)
- The video: [I Made AI Good At Design. Yes, Actually!](https://www.youtube.com/watch?v=k0crr9fqh-8)
- YouTube: [@AI.Tooltip](https://www.youtube.com/@AI.Tooltip)
- Website: [aitooltip.com](https://aitooltip.com)

If the skills help you, a ⭐ on this repo helps other people find it.

## License

[MIT](LICENSE). Use them, change them and share them. Keep the copyright notice when you do.
