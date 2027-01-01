---
title: What's new in Jabali Studio
description: Release notes for Jabali Studio. New Bali features, AI models, asset tools and fixes in each release, newest first, with links to the docs.
sidebar:
  label: What's new
---

New features and improvements in each Jabali Studio release, newest first. Studio tells you when a new version is available; see [Update Jabali Studio](/docs/studio/install/#update-jabali-studio). For announcements as they happen, see [Product updates](https://www.jabali.ai/product-updates/) on jabali.ai.

## v0.30.3-beta (December 18, 2026)

- **New image models**: choose **GPT Image 2.6 Flare**, the default image model, or **GPT Image 2.6 Sunburst**. The 2.5 models remain under **Legacy Models**. See [Image models](/docs/studio/assets/images/#image-models).
- **More image sizes**: Nano Banana models offer square, portrait and landscape presets. Actual output dimensions may vary. See [Sizes and options by model](/docs/studio/assets/images/#sizes-and-options-by-model).
- **Imported-game details**: Studio generates descriptions and artwork in the background after an import. Wait for generation to finish before saving changes to those details. **Poster** and **App icon** are optional when publishing. See [Check an imported game's details](/docs/studio/open-a-project/#check-an-imported-games-details) and [Publish an imported game](/docs/studio/publish/#publish-an-imported-game).
- **Windows app menu**: use **Open application menu** in the title bar to reach **Help → Check for Updates...**. Startup recovery can offer **Download Installer**. See [Install and update Studio](/docs/studio/install/).
- **Winter Home**: a snowy woodland and an interactive Arctic fox are available during December, January and February. See [Winter Home](/docs/studio/settings/#winter-home).
- **Plugin installation**: status stays visible when you leave settings and return. Wait for an installation to finish before starting another in the same project. See [Install a plugin](/docs/studio/plugins/#install-a-plugin).
- Fixes include clearer game-creation errors, smoother game previews, and update progress closing correctly during startup recovery on Mac. See [Playtest your game](/docs/studio/playtest/) and [Update Jabali Studio](/docs/studio/install/#update-jabali-studio).

## v0.30.2-beta (December 3, 2026)

- **Sparks usage**: affected accounts again show usage, applicable caps and refresh information in **Plan & Billing**. Bali also recognizes more exhausted-usage errors and shows a usage-limit notice. See [Sparks and usage](/docs/studio/sparks/).
- **Godot export settings**: adding a Windows export preserves your customized Web export settings. See [Godot projects](/docs/studio/engines/#godot-projects).

## v0.30.1-beta (December 2, 2026)

- **Project recovery**: opening errors offer **Reload Project**, **Report Issue** and **Back to Home**. See [A project won't open](/docs/studio/troubleshooting/#a-project-wont-open).
- **Plugin details** open when some help sections are missing. See [What each plugin page tells you](/docs/studio/plugins/#what-each-plugin-page-tells-you).
- A Godot preview-loading problem is fixed. See [Reload or rebuild](/docs/studio/playtest/#reload-or-rebuild).

## v0.30.0-beta (November 25, 2026)

- **Import existing projects**: bring a Godot, Vite web or plain HTML game into Studio from a folder, a ZIP or TAR archive, or a Git repository that doesn't need a sign-in, then keep building with Bali. See [Import an existing project](/docs/studio/open-a-project/#import-an-existing-project).
- **Multiple threads with Bali**: each project can now have several conversations with Bali. Start a **New thread** without losing the old one, then rename, archive, restore and switch between threads. New threads get a title automatically. See [Work in multiple threads](/docs/studio/bali/#work-in-multiple-threads).
- **Play in your browser**: the run button in the toolbar now offers **Run in browser** as well as **Run in new window**, so you can test on a bigger screen while you keep building. See [Play in your browser or a separate window](/docs/studio/playtest/#play-in-your-browser-or-a-separate-window).
- **Target Polycount** for 3D models now follows the **Mesh Type** you pick: up to 300,000 for **Standard**, and up to 30,000 for **Smart Topology** and **Lowpoly**. See [3D model settings](/docs/studio/assets/3d-models/#settings).
- A **Thanksgiving** seasonal theme, on by default in the US during Thanksgiving week. Elsewhere, turn it on in **Settings → Appearance**.
- Fixes: unsaved script edits are kept when files change outside Studio, publishing and project loading are more reliable, and error messages are more helpful.

## v0.29.1-beta (November 11, 2026)

- **New 3D models never overwrite existing ones.** If a model with the same name already exists, Studio saves the new one under the next free name, such as `chest-1`. See [Models with the same name](/docs/studio/assets/3d-models/#models-with-the-same-name).
- Starting a new 3D model after cancelling one no longer shows the old preview or jumps ahead to **Done**. Each new request shows a placeholder until its own preview is ready. See [Generate a 3D model](/docs/studio/assets/3d-models/#generate-a-3d-model).
- Skills sync more reliably. A missing or broken skill folder no longer stops your other skills from syncing. See [Agent Skills](/docs/studio/skills/).
- Fixes: on Windows, Studio no longer shows an error if a project folder disappears while it's opening, and watching your project files for changes recovers better from errors.
- Studio's desktop runtime and core components are updated with the latest security fixes.

## v0.29.0-beta (November 7, 2026)

- **macOS 13 or later is now required.** Studio runs on a newer desktop engine for better performance and security. See [System requirements](/docs/studio/install/#system-requirements).
- **Choose your seasonal themes**: **Settings → Appearance** now lists current and upcoming themes, each with its own switch. The **Seasonal decorations** switch still turns them all off. See [Settings](/docs/studio/settings/#app-settings).
- Long conversations with Bali stay on track. Follow-up questions pick up where you left off, even after large screenshots and tool results.
- If you run out of Sparks, Bali now shows the usual usage-limit message instead of a confusing error. See [When you reach your limit](/docs/studio/sparks/#when-you-reach-your-limit).
- Choosing a reasoning level for **GPT 6 Astra** no longer causes errors. See [Reasoning](/docs/studio/models-and-behavior/#reasoning).
- On Windows, long file paths now work, so uploaded files and 3D model textures keep their original names.
- Deleting the local copy of a Godot project is safer. Studio shuts Godot's tools down cleanly first and keeps your files if anything goes wrong. See [Free up disk space](/docs/studio/open-a-project/#free-up-disk-space).
- The Godot layout editor is now included when you install Studio.
- Image previews skip formats that can't be displayed, and uploading 3D models no longer shows missing-file errors.

## v0.28.0-beta (November 4, 2026)

- **Bali can look at your game.** With supported models, Bali can open the images in your project and ask for a screenshot of the game preview, which it only gets with your approval. Bali checks what it sees and keeps working. See [Let Bali look at your game](/docs/studio/bali/#let-bali-look-at-your-game).
- **Plugins for web games**: install plugins from the Jabali catalog in web projects, and Bali knows how to set them up in your game. Every package is checked before it's installed. See [Plugins](/docs/studio/plugins/#plugins-in-web-projects).
- **Reload or rebuild**: the preview button in the toolbar now offers **Reload** and **Rebuild** and remembers your choice. In web projects, click **Retry** if the game fails to start. See [Playtest your game](/docs/studio/playtest/#reload-or-rebuild).
- Publishing copes better with slow connections. If a publish request times out, Studio keeps checking in the background instead of submitting your game twice. See [Publish your game](/docs/studio/publish/#troubleshooting).
- Generated 3D models are saved together with their textures, so what you generate is what you get in your scene. See [3D models](/docs/studio/assets/3d-models/#generate-a-3d-model).
- **Seasonal decorations** for November. Turn them off in **Settings → Appearance**.
- The **Docs** item in the **Help** menu opens the latest Jabali docs.
- Fixes: Godot downloads recover from corrupted cached files, missing project folders and Windows file watching are handled more safely, and code editing support starts more reliably.

## v0.27.4-beta (October 2, 2026)

- **GPT 6.1 Sol** joins the model list. It performs close to GPT 6 Astra on coding and complex work and uses around 80% fewer Sparks than GPT 6 Astra for comparable token usage. Savings vary by task and reasoning setting. See [Models and behavior](/docs/studio/models-and-behavior/).
- **Five new image models**: GPT Image 2.5 Sunburst (the new default), GPT Image 2.5 Flare, Nano Banana 2 Lite, MAI Image 2.6 and MAI Image 2.6 Flash. Older image models are under **Legacy Models**, and you can still regenerate images from saved requests with your settings preserved. See [Images](/docs/studio/assets/images/).
- **Seasonal decorations** for October. Turn them off in **Settings → Appearance → Seasonal decorations**.

## v0.27.3-beta (September 25, 2026)

- More reliable sign-in, including a fix for an issue that could stop some Windows users from signing in. See [Sign in to Jabali Studio](/docs/studio/sign-in/#if-sign-in-fails).
- Bali recovers from temporary problems on its own. When the AI model is busy or the connection drops, Bali retries automatically and shows a countdown while it waits. If a reply stalls, you see an error with a **Retry** button instead of a reply that looks finished. See [When a request is interrupted](/docs/studio/bali/#when-a-request-is-interrupted).
- If a chat stops because you ran out of Sparks, Studio shows **Additional Sparks are now available.** as soon as your Sparks are back. Click **Continue** to resume the interrupted request, or type a different message. See [Sparks and usage](/docs/studio/sparks/#when-you-reach-your-limit).

## v0.27.2-beta (September 18, 2026)

- New models: **GPT 6 Astra** and **GLM 5.3**. **Grok 4.6** now supports reasoning.
- Model capabilities are shown more accurately in the model menu.
- Bali keeps the working files it creates while running shell commands better organized.
- Stability fixes, including for macOS builds.

## v0.27.1-beta (September 1, 2026)

- Fixed Studio slowing down or freezing in very long Bali conversations.
- Fixed game previews getting stuck on mute.
- Drag and drop works again for [attachments](/docs/studio/attachments/), even while the game preview is open.
- New model: **Gemini 3.7 Flash**.
- Studio now warns you when the selected model can't see images, before you send them.
- Shell commands always run in the correct project, even when you switch projects.

## v0.27.0-beta (August 31, 2026)

- **[Video generation](/docs/studio/assets/video/)**: create cutscenes, intros and other video from a prompt, with optional first and last frames, style references, reference images and continuation of an existing video.
- **[Rig and animate 3D characters](/docs/studio/assets/3d-models/#create-an-animated-character)**: generate characters in an A-pose or T-pose, rig them, then pick from suggested animations.
- **Build games from your own material**: upload images, design documents, Markdown, JSON and other files, and Bali uses them as source material. See [Attachments](/docs/studio/attachments/).
- New models with reasoning: **GLM 5.2** and **Kimi K3**.
- Bali can inspect 3D models in more detail, and Studio displays them better.
- Studio can read the generation information embedded in PNG images from popular image tools.

## v0.26.6-beta (August 13, 2026)

- **[Image segmentation](/docs/studio/assets/images/#segment-an-image)**: isolate a character, prop, building or other element from an image.
- **[Depth maps](/docs/studio/assets/images/#create-a-depth-map)**: create a grayscale depth pass from an image for parallax, fake-3D layering and lighting effects.
- **[Skyboxes](/docs/studio/assets/skyboxes/)**: Bali finds the closest match for your world in a library of ready-made skyboxes instead of generating one from scratch.

## Sparks efficiency update (August 4, 2026)

An efficiency upgrade across all Jabali products means many AI workflows use significantly fewer [Sparks](/docs/studio/sparks/), with some workloads using up to 75% fewer. It applies automatically.

## v0.26.5-beta (August 3, 2026)

- New models: **GPT-5.6 Sol**, **GPT-5.6 Terra** and **GPT-5.6 Luna**.
- New image model: **GPT Image 2**.
- **Project archiving**: inactive projects can be archived automatically to keep your list focused, and you can archive and unarchive projects yourself. Archived projects are read-only, not deleted. See [Open and manage projects](/docs/studio/open-a-project/#archive-a-project).
- Faster project browsing for large libraries.
- Fixed audio not playing in some game previews.

## v0.26.4-beta (July 2, 2026)

- **Open FriendJam games in Jabali Studio** and keep building with Bali. Includes a FriendJam mobile device preview. See [Open and manage projects](/docs/studio/open-a-project/#open-a-friendjam-game).
- Default [Agent Skills](/docs/studio/skills/) are installed automatically for your project type, and library skills stay up to date.
- A new indicator shows which projects are downloaded to your computer.
- The home screen only lists projects you can open and edit in Studio.
- New default sound effects model.

## v0.26.3-beta (June 22, 2026)

- More reliable [skill](/docs/studio/skills/) installation and updates, and better sharing of skills across projects.
- Clearer messages when you reach a [usage limit](/docs/studio/sparks/).

## v0.26.2-beta (June 14, 2026)

- Bali understands TypeScript, TSX and JSX code structure, and TypeScript editing in Studio is smoother.
- Newer music and sound effect models and better background removal. See [Audio and speech](/docs/studio/assets/audio/).
- New model: **Gemini 3.5 Flash**.
- Fixed Bali actions getting stuck on **Queued...**.

## v0.26.1-beta (June 10, 2026)

- Better setup and project detection for web game projects.
- More reliable runtime logs in the game preview.

## v0.26.0-beta (June 2, 2026)

- **Web game projects**: build with Phaser, Three.js, React Three Fiber, Babylon.js, PlayCanvas or your own JavaScript or TypeScript stack, with fast builds, type checking, linting, formatting and unit tests set up for you. See [Engines and web projects](/docs/studio/engines/).

## v0.25.0-beta (May 22, 2026)

- **[Shell tool](/docs/studio/shell/)** (experimental): Bali can run commands in your project folder using bash, zsh or PowerShell, with your approval.
- Godot downloads now show progress.
- Fixes for game titles and posters when publishing.

## v0.24.2-beta (May 19, 2026)

- More reliable [skill](/docs/studio/skills/) loading and validation.
- Better performance when using [MCP](/docs/studio/mcp-servers/) tools.
- Fixes for new and untitled games.

## v0.24.1-beta (May 12, 2026)

- Fixed external libraries and assets not loading in some web game previews.

## v0.24.0-beta (May 11, 2026)

- **[Agent Skills](/docs/studio/skills/)**: install reusable skills by dragging in Markdown or ZIP files.
- Most people on the Jabali Studio waitlist now have access. If you still can't get in, [contact support](/docs/support/).

## v0.23.3-beta (May 6, 2026)

- More ways to add and set up [MCP servers](/docs/studio/mcp-servers/).
- Bali understands the structure of Markdown files, such as design docs.

## v0.23.2-beta (May 5, 2026)

- **[MCP servers](/docs/studio/mcp-servers/)**: connect Bali to external tools over STDIO, HTTP or SSE, with per-tool access control and approvals.
- Bali uses less context while staying accurate in long conversations and large projects.
- Bali navigates code by symbols (functions, classes and so on) and understands Godot `.tscn` and `.tres` files.
- Drag and drop files into the Scripts, Assets and Layouts tabs and into Bali's chat.

## v0.23.1-beta (April 27, 2026)

- **[Speech](/docs/studio/assets/audio/#generate-speech)**: generate voice lines and narration with text-to-speech.
- Send images and [screenshots](/docs/studio/attachments/#take-a-screenshot-of-your-game) to Bali in chat.
- Support for Godot plugins that aren't in the catalog, including GDExtension plugins. See [Godot plugins](/docs/studio/plugins/).
- New models: **Gemini 3** and newer, plus the **Nano Banana 2** and **Nano Banana Pro** image models.

## v0.23.0-beta (April 16, 2026)

- **[Sparks](/docs/studio/sparks/)** replace fixed message limits, so simple tasks cost less and bigger tasks can use more when needed. The billing panel is refreshed to match.
- Bali can inspect 3D models, and Studio supports OBJ, FBX and STL files.
- Repeated log lines collapse automatically.
