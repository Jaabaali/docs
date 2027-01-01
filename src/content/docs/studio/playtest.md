---
title: Playtest your game in Jabali Studio
description: Play your game in Jabali Studio, in your browser or in its own window, check it on phone and tablet screens, read the logs, and rebuild after changes.
sidebar:
  label: Playtest your game
---

Play your game after every change, while what you just asked Bali for is fresh in your mind. Short, frequent tests catch problems early, when they're easy to describe and quick to fix.

## Play in Studio

The **Preview** tab runs your game inside Studio. You can play from the start or jump to a specific scene. In Godot projects, the preview shows your latest changes only after you [rebuild](#reload-or-rebuild).

![Previewing a character simulation game inside Jabali Studio while Bali reports progress](../../../assets/studio/studio-preview-playtest.webp)

:::tip[Wait for Bali to finish]
If you test while Bali is still editing files, you may be running a half-finished change. Wait until Bali finishes, then rebuild and test again.
:::

## Play in your browser or a separate window

To test on a bigger screen while you keep building, open your game outside the **Preview** tab:

- Click the gamepad button (**Run in browser**) in the toolbar to open your game in your default web browser.
- To play in a separate Studio window instead, click the arrow next to the gamepad button and choose **Run in new window**.

Both open the game's current build. In Godot projects, [rebuild](#reload-or-rebuild) first to include your latest changes.

<!-- TODO screenshot: the toolbar's gamepad button with its menu open, showing Run in browser and Run in new window -->

## Check other screen sizes

Above the preview, you'll find these controls:

- **Dimensions**: preview your game at a different screen size. Choose **Native**, a phone (such as iPhone 14 Pro, Pixel 7 or Galaxy S20), a tablet (iPad Air), **FriendJam Mobile**, or a desktop size from 800 × 600 to 1920 × 1080.
- **Rotate**: switch between portrait and landscape on phones and tablets.
- **Fit to View** / **Actual Size**: scale the device to fit the pane, or show it at full size.
- **Mute Audio** / **Unmute Audio**: control the game's sound.

## Reload or rebuild

The preview button in the toolbar has two actions. Click the arrow next to it to pick one:

- **Reload** restarts the game from the current build. It's the quickest way to play again from the start.
- **Rebuild** builds the game again with your latest changes, then restarts the preview.

The button keeps the action you picked, so the next click repeats it. Studio remembers your choice on this computer for each engine. Godot projects start with **Rebuild** and web projects with **Reload**.

<!-- TODO screenshot: the preview button in the toolbar with its menu open, showing Reload and Rebuild -->

For Godot projects, a banner tells you when **Build is out of date**. Click **Rebuild** to update the preview. If **Last build failed**, click **Diagnose with Bali** to have Bali find and fix the problem.

In web projects, if the preview can't start, you see **Unable to start the preview. Please try again.** Click **Retry** to rebuild and try again.

If a Godot preview fails to load, first [update Jabali Studio](/docs/studio/install/#update-jabali-studio) to get the preview-loading fixes, then rebuild. If it still fails, check the logs and follow [The playtest is stuck or won't load](/docs/studio/troubleshooting/#the-playtest-is-stuck-or-wont-load).

## Read the logs

Open the logs below the preview to see what your game is printing while it builds and runs. Click **Ask Bali** in the logs to have Bali look at an error.

For advanced debugging, click **Show DevTools** above the preview to open the browser developer tools.

To check a published game, open its link in your browser and use the browser's developer console. Bali can't see those logs, so copy any errors into the chat. See [Help Bali see what you see](/docs/studio/debugging/#help-bali-see-what-you-see).

## Play it the way players will

[Publish your game](/docs/studio/publish/) and open its link to play it in a browser, exactly as your players will. You can publish as often as you like, and each publish creates a version you can go back to.

## What to look for

- **Does it match your idea?** Check the core mechanics, content, audio and visuals.
- **Does a new player understand it?** If you need to explain a rule, the game probably should too. See [Polish: what playtesters notice](/docs/studio/design-and-polish/#polish-what-playtesters-notice).
- **Does it run smoothly?** Test 3D games on a computer that isn't built for gaming.
- **What breaks?** Note exactly what you did, what you expected and what happened, then [tell Bali](/docs/studio/debugging/#be-descriptive-when-reporting-bugs).

Play it through more than once. New problems turn up every time.

## Related pages

- [Debug with Bali](/docs/studio/debugging/)
- [Troubleshooting](/docs/studio/troubleshooting/)
- [Studio interface](/docs/studio/interface/)
