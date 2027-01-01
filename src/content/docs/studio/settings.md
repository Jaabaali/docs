---
title: Jabali Studio settings reference
description: Where to find every Jabali Studio setting, from appearance, profile, billing, MCP, shell and skills to per-project game and AI settings for Bali.
sidebar:
  label: Settings
---

Jabali Studio has two kinds of settings:

- **App settings** apply everywhere: your profile, plan, appearance and the tools Bali can use.
- **Project settings** apply to one game: its name and poster, plugins, and how Bali works on it.

## App settings

Click your avatar and choose **Settings**. On Mac, you can also choose **Jabali Studio → Settings** from the menu bar.

| Tab            | What you can do                                                                                           |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| **Appearance** | **Seasonal decorations** turns all seasonal themes on or off, like the spider webs in October or the falling leaves in November. Under **Current seasonal themes**, turn individual themes on or off. Themes show up in the list a week before they start. Decorations don't animate if your computer is set to reduce motion. |
| **Profile**    | Edit your **Full Name**, **Username** and **Creator Tag**, add social links, and copy your **User ID**.   |
| **Billing**    | See your plan, your Sparks usage and when it refreshes, and upgrade. See [Sparks and usage](/docs/studio/sparks/). |
| **MCP**        | Add and manage MCP servers that give Bali extra tools. See [MCP servers](/docs/studio/mcp-servers/).      |
| **Shell**      | Choose which shell Bali uses to run commands and manage saved approvals. See [Shell tool](/docs/studio/shell/). |
| **Skills**     | Install, create and manage Agent Skills. See [Agent Skills](/docs/studio/skills/).                        |
| **Logout**     | Sign out of Jabali Studio.                                                                                |

### Winter Home

The **Winter** theme adds a snowy woodland and an interactive Arctic fox to the home screen during December, January and February.

1. Open **Settings → Appearance**.
2. Turn on **Seasonal decorations**.
3. Enable **Winter** under **Current seasonal themes**.
4. Return to the home screen and select **Click to play** to control the fox.

| Key | Action |
| --- | ------ |
| A / D or Left / Right arrow | Move |
| S or Down arrow | Lie down |
| W or Up arrow | Stand or jump |
| Esc | Exit play mode |

Turn off **Winter** to hide that theme, or turn off **Seasonal decorations** to hide all seasonal themes.

<!-- TODO screenshot: Winter in Appearance settings and the home screen with the Arctic fox's Click to play control -->

## Project settings

Open a project and click the gear icon (**Open Project Settings**) in the top-right toolbar. Project settings have two sections.

### Game settings

| Setting              | What it does                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| **Active / Archived**| Archive the game to make it read-only, or switch it back to active. See [Archive a project](/docs/studio/open-a-project/#archive-a-project). |
| **View Page**        | Open the game's page on Jabali.                                                                        |
| **Game Poster**      | The cover image players see.                                                                           |
| **Game Name**        | The game's title.                                                                                      |
| **Game ID**          | The game's unique ID. Useful when you contact support.                                                 |
| **Game Description** | The short pitch players read.                                                                          |
| **Plugins**          | Install curated plugins in Godot and web projects. See [Plugins](/docs/studio/plugins/).               |

Click **Save Changes** after editing the poster, name or description.

### AI settings

These settings control how Bali works on this project. You can change the most common ones from the chat too. See [Models and behavior](/docs/studio/models-and-behavior/).

| Setting              | What it does                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| **AI Model**         | The model Bali uses for this project's conversations.                                                  |
| **Reasoning Effort** | How much thinking to request from models that support reasoning. **Default** uses Medium.              |
| **Behavior**         | How independently Bali works: **Autonomous**, **Collaborative**, **Cautious** or **Creative**.         |
| **Instructions**     | Anything Bali should always know about your game. Click **Save Instructions** when you're done.        |
| **MCP Servers**      | Choose which MCP servers are active for this project.                                                  |
| **Project Shell**    | Use the global shell settings or override them, and review approvals saved for this project.          |
| **Skills**           | Turn individual skills on or off for this project.                                                     |

:::tip[What to put in Instructions]
Use **Instructions** for things you'd otherwise repeat in every chat: the art style, the target audience, naming conventions, a reading level for dialogue, or "always keep the UI in the bottom-left corner". Keep them short and specific.
:::
