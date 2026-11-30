---
title: Using Bali, the AI Producer in Jabali Studio
description: How to use Bali, the AI assistant in Jabali Studio, to ask about your game, edit content, regenerate assets, explain code and debug, with example prompts.
sidebar:
  label: Using Bali
---

Bali is the AI assistant built into Jabali Studio. It helps you understand, edit and expand your game using natural language. Whether you're tweaking gameplay, fixing logic, editing character bios or exploring what's in your game, you do it all by chatting with Bali.

## What can Bali do?

You can use Bali to:

- **Answer questions** about your game's characters, levels, logic or assets
- **Edit content** such as scene descriptions, story flow, dialogue and character traits
- **Regenerate assets** from updated prompts
- **Debug** scenes or test branching logic
- **Explain code** that controls game behavior, such as roguelike modifiers
- **Suggest improvements** to writing, pacing or structure
- **Create assets**: images, video, music, sound effects, speech, skyboxes and 3D characters. See [Create assets](/docs/studio/assets/).
- **Use your references**: design documents, images, screenshots and data files you attach. See [Attachments](/docs/studio/attachments/).
- **Check its work visually** by looking at images in your project and, with your approval, at screenshots of your game. See [Let Bali look at your game](#let-bali-look-at-your-game).
- **Run project commands** such as installing packages or running tests, with your approval. See [Shell tool](/docs/studio/shell/).
- **Use extra tools and know-how** from [MCP servers](/docs/studio/mcp-servers/) and [Agent Skills](/docs/studio/skills/)

**Watch:** [Bali traces a bug through the logs and fixes it](https://youtu.be/Er8g4jMJa9Q?t=3343) (1:05, from the masterclass *AI Game Jam Masterclass*)

<div class="video-embed"><iframe src="https://www.youtube-nocookie.com/embed/Er8g4jMJa9Q?start=3343&amp;end=3408" title="Video: Bali traces a bug through the logs and fixes it" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>

## How to use Bali

1. Launch Jabali Studio.
2. [Open a project](/docs/studio/open-a-project/).
3. Find Bali's chat panel on the left side of the Studio.
4. Type your prompts and questions in the chat box.

![Bali's chat panel introducing what it can help with, next to a game preview](../../../assets/studio/bali-chat-panel.webp)

**Watch:** [How Studio plans a task and hands it to Bali's agents](https://youtu.be/QUF5JYjUqy4?t=190) (0:32, from the tutorial *Build a Custom Phaser Game from Scratch with AI*)

<div class="video-embed"><iframe src="https://www.youtube-nocookie.com/embed/QUF5JYjUqy4?start=190&amp;end=222" title="Video: How Studio plans a task and hands it to Bali's agents" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>

## The chat box

- Click **+** to **Attach files**, **Add MCP server**, **Add agent skill** or **Take screenshot** of the game preview. You can also drag files straight onto the panel.
- Click the model chip next to **+** to change the **Model**, **Behavior** and **Reasoning** Bali uses for this project. See [Models and behavior](/docs/studio/models-and-behavior/).
- After each reply, Bali suggests next steps as buttons under the chat. Click one to send it.
- At the top of the panel, the thread menu shows which conversation you're in, and the **+** next to it starts a **New thread**. See [Work in multiple threads](#work-in-multiple-threads).
- **Report** (the bug icon) sends a bug report to the Jabali team.

## Work in multiple threads

Each project can have several conversations with Bali, called threads. Start a new thread for a new task without losing the conversation you had before, and switch back to it at any time. Starting or switching threads doesn't change your project.

The thread menu (**Switch threads**) at the top of Bali's panel shows the title of the thread you're in. New threads get a title automatically, and a name you choose yourself always takes priority.

- **Start a new thread**: click **+** (**New thread**) next to the thread menu.
- **Switch threads**: click the thread menu and choose a thread. Each one shows when it was last used and how many messages it has.
- **Rename a thread**: in the thread menu, click **⋯** next to the thread and choose **Rename**. Enter a **Thread title** of up to 100 characters and click **Save**.
- **See thread details**: click **⋯** and choose **Details** to see when the thread was created, when it was last active, how many messages it has, and the model and behavior it uses.
- **Archive a thread**: click **⋯** and choose **Archive** to hide it from the list. To bring it back, open the **Archived** tab in the thread menu, click **⋯** and choose **Restore**.

While Bali is working on a request, wait for it to finish before you start or switch threads.

<!-- TODO screenshot: Bali's thread menu open, showing the Threads and Archived tabs, the New thread button and a list of threads -->

## Approving Bali's actions

For actions that reach outside your project files, Bali asks first. An approval card appears in the chat:

- **Shell Approval Required** when Bali wants to run a command. See [Shell tool](/docs/studio/shell/#approve-commands).
- **MCP Tool Approval Required** when Bali wants to use a tool from an MCP server. See [MCP servers](/docs/studio/mcp-servers/#approve-tool-calls).
- A screenshot request with **Capture now** when Bali wants to see your game preview. See [Let Bali look at your game](#let-bali-look-at-your-game).

Asset generation works the same way: Bali prepares a request card, and nothing is generated until you click **Generate**.

**Watch:** [Review and accept code changes](https://youtu.be/QUF5JYjUqy4?t=588) (0:21, from the tutorial *Build a Custom Phaser Game from Scratch with AI*)

<div class="video-embed"><iframe src="https://www.youtube-nocookie.com/embed/QUF5JYjUqy4?start=588&amp;end=609" title="Video: Review and accept code changes" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>

## Let Bali look at your game

With supported models, Bali can look at the images in your project and at your running game, then keep working from what it sees. That way Bali can catch layout problems and sprites that look wrong.

- **Images in your project**: Bali opens PNG, JPEG, WebP and GIF files in your project when it needs to check them. For a GIF, it sees the first frame.
- **Screenshots of your game**: Bali asks first. A card in the chat explains what Bali wants to check.

To share a screenshot:

1. Open the **Preview** tab and get the game into the state Bali asked about.
2. Click **Capture now**. Only the game preview is shared with Bali.

To continue without a screenshot, click **Cancel**. After Bali looks at an image, the chat shows **Image inspected** with the image it saw.

<!-- TODO screenshot: Bali's screenshot request card with the Capture now and Cancel buttons -->

Bali can only look at images with models that support them. If the selected model can't see images, choose another one in the [model menu](/docs/studio/models-and-behavior/).

To show Bali something yourself, [take a screenshot](/docs/studio/attachments/#take-a-screenshot-of-your-game) and attach it to your message.

## Example prompts

| Goal                  | What to ask                                                          |
| --------------------- | -------------------------------------------------------------------- |
| Understand game state | "What are the main story branches in this game?"                     |
| Modify content        | "Change the scene where the player meets the ghost to make it funnier." |
| Improve dialogue      | "Rewrite this dialogue to sound more sarcastic."                     |
| Describe assets       | "What visual assets are used in Level 3?"                            |
| Regenerate a scene    | "Regenerate the dream sequence scene in a noir style."               |
| Debug                 | "Why does Scene 2 not link to the ending?"                           |
| Code help             | "What does this modifier script do in the combat scene?"             |

**Watch:** [A vague request next to a design-based prompt](https://youtu.be/AbQ3S1MjLQU?t=2180) (2:14, from the masterclass *Designing Game Systems That Feel Good*)

<div class="video-embed"><iframe src="https://www.youtube-nocookie.com/embed/AbQ3S1MjLQU?start=2180&amp;end=2314" title="Video: A vague request next to a design-based prompt" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div>

## Get better results

Bali does its best work with clear, focused requests. [Write prompts Bali can act on](/docs/studio/prompting/) shows how to plan, size and word them, and [Debug with Bali](/docs/studio/debugging/) covers bug reports and getting unstuck.

## When a request is interrupted

Bali recovers from short interruptions on its own. If the AI model is busy or the connection drops before Bali starts replying, Bali retries automatically and shows a **Retrying** status with a countdown while it waits.

<!-- TODO screenshot: Bali's chat showing the Retrying status with its countdown -->

If Bali still can't get a reply, or a reply stalls partway, the chat shows an error with a **Retry** button. Click **Retry** to send the request again. Once Bali has started replying, it doesn't resend the request on its own.

If the chat stopped because you ran out of Sparks, see [When you reach your limit](/docs/studio/sparks/#when-you-reach-your-limit).

## Limitations

- Bali works best on one project at a time.
- Bali can't access unpublished Jabali Web-only drafts. Load them in Studio first.
- Regenerating assets can take longer than text edits.
- Some AI models can't see images. Studio warns you if the selected model can't read an image you've attached.
- In very long conversations, Bali may run out of room for context. If that happens, start a [new thread](#work-in-multiple-threads) and summarize where you are.

## Use cases

- Polish your narrative with fewer clicks
- Rapidly iterate on character backstories
- Use AI as your writing collaborator, code reviewer or test assistant
- Make bulk edits to scenes and branches in plain language

Let Bali handle the heavy lifting while you focus on creativity. Fire it up, ask away and watch your game evolve in real time.

## Related pages

- [Write prompts Bali can act on](/docs/studio/prompting/)
- [Debug with Bali](/docs/studio/debugging/)
- [Bali best practices](/docs/studio/bali-best-practices/)
- [Models and behavior](/docs/studio/models-and-behavior/)
- [Sparks and usage](/docs/studio/sparks/)
- [Jabali Studio FAQ](/docs/studio/faq/)
