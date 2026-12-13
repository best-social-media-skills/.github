<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg"><img src="./assets/logo-light.svg" alt="Best Social Media Skills" width="480"></picture></p>

# Best Social Media Skills

Best Social Media Skills publishes open-source agent skills that help an AI agent write, check, preview and publish posts on Facebook, Instagram, TikTok and YouTube. They work in agents that read `SKILL.md` files, such as Claude Code, Codex, Cursor, Gemini CLI and GitHub Copilot. Writing, checking and previewing run on your computer with no account, and nothing is published before you say yes.

## Skills

Each platform has its own skill in its own repository, so you install skills only for the platforms you post to.

<!-- skills:start -->

| Platform | What the skill covers | Install | Version |
| --- | --- | --- | --- |
| [Facebook](https://github.com/best-social-media-skills/facebook-skill) | Page posts: text, link, photo, album, video, Reel and Story | `npx skills add best-social-media-skills/facebook-skill` | 0.1.0 |
| [Instagram](https://github.com/best-social-media-skills/instagram-skill) | Posts, Reels, carousels and Stories | `npx skills add best-social-media-skills/instagram-skill` | 0.1.0 |
| [TikTok](https://github.com/best-social-media-skills/tiktok-skill) | Videos, photo carousels and in-app drafts | `npx skills add best-social-media-skills/tiktok-skill` | 0.1.0 |
| [YouTube](https://github.com/best-social-media-skills/youtube-skill) | Videos, published now or scheduled | `npx skills add best-social-media-skills/youtube-skill` | 0.1.0 |

<!-- skills:end -->

The skills write and publish posts, but do not answer comments or read statistics.

## Quick start

You need Node.js 22 or later and an agent that reads Agent Skills. The `skills` command needs Node.js 22.20 or later.

1. Install a skill, here the one for Instagram. The command asks which agents to install it for.

   ```sh
   npx skills add best-social-media-skills/instagram-skill
   ```

2. Put your photo in the project folder and ask your agent for the post:

   > Write the Instagram post about our new rye sourdough, out tomorrow at 7am. Use photos/rye.jpg.

3. The agent writes the post, checks it and gives you the path of a preview page. Open the page in your browser and ask for changes until the post looks right.

4. To publish from the agent, connect your Instagram account as the [skill's README](https://github.com/best-social-media-skills/instagram-skill) explains. You can also stop at step 3 and post by hand.

## How it works

1. The agent writes the post for the platform and format you asked for, and saves it in a JSON file. It asks for what it still needs, such as the account or the time.
2. A script checks the post offline, against the platform's limits and the fields each format takes. For example, it reports an Instagram caption over 2,200 characters or a YouTube title over 100.
3. A second script writes the preview, an HTML page that shows the post in the frame of its format, with each count next to its limit.
4. The agent shows you the exact text, media, account and time, and publishes once you say yes. If anything changes after that, it asks again. It can also schedule the post or add it to a queue, and tell you later whether it went out.

## Supported agents

The `skills` command asks which agents to install for. Most agents also have their own way to install a skill:

| Agent | How to install a skill |
| --- | --- |
| Claude Code | Plugin |
| Codex | Plugin |
| Cursor | Plugin cloned into its local plugins folder |
| Gemini CLI | Extension |
| Antigravity | Plugin |
| GitHub Copilot | Copilot CLI plugin, or `gh skill install` |
| VS Code | A copy of the skill folder in your project |
| Claude.ai | Upload of the zip from the skill's releases page |

The commands for all these agents are in each skill's README. The plugins and the extension also add the MCP server the agent publishes through. `npx skills add`, the zip and a copied folder add the skill only.

## What works with no account

| With no account, on your computer | With an account |
| --- | --- |
| Writing and editing the text | Uploading photos and videos |
| Checking the post against the platform's limits | Publishing now, scheduling or adding to a queue |
| Previewing the post | Checking whether a post went out, with its link |
| Advice on formats and limits | On TikTok, reading what your account allows |

The account is with the service named in the skill's README. That README also lists what leaves your computer at each step.

## FAQ

### What is an agent skill?

An agent skill is a folder with a `SKILL.md` file of instructions that an AI agent loads when your request matches it. The folder can also contain scripts and reference files. In these skills, those are the offline check, the preview and the platform's limits. The Claude Code documentation has a [longer explanation](https://code.claude.com/docs/en/skills).

### Which platforms are covered?

The skills cover Facebook, Instagram, TikTok and YouTube. On Facebook they post to Pages, since personal profiles cannot be connected. To publish on Instagram you need a Business or Creator account.

### Do I need an account?

You can write, check and preview a post without an account. Publishing, scheduling and queueing need an account with the service named in the skill's README, connected to your Page, account or channel.

### What does it cost?

The skills are free and open source, under the MIT License. Publishing uses the service named in the skill's README. That service has a free plan you can start on, and the README lists the plan's allowances and links to current prices.

### Can the agent publish without asking me?

No, each skill tells the agent to show you the exact post and wait for your approval before it publishes, schedules or queues anything. If one word changes after you approve, it asks again.

### Are these official tools of the platforms?

No, this project is not affiliated with, endorsed by or sponsored by Meta, TikTok or Google. The platform names are trademarks of their owners and appear here only to say what each skill is for.

### How do I report a bug or ask for a platform?

Open an issue in the repository of the skill that has the bug. Include the command, its output and your Node.js version, but never include a key. To ask for a new platform, open an issue in the [`.github` repository](https://github.com/best-social-media-skills/.github).

## License

The skills are under the MIT License. Each skill's repository has its own `LICENSE` file. The text of this page is under [the same license](https://github.com/best-social-media-skills/.github/blob/main/LICENSE).
