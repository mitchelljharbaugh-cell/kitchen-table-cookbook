# The Kitchen Table

A digital cookbook with an AI cooking teacher, built to run as a Claude artifact and to work well on a phone.

- **Ask the Chef.** Get dinner ideas from your own recipes, fix a dish that's going wrong, swap ingredients, or take a short lesson. The Chef can look things up online and show its sources.
- **Talk to it.** Tap any microphone and a full-screen space opens, already listening. Ask your question, and it sends when you stop talking. Where the browser has no microphone for pages, such as the Claude phone app, it opens the keyboard so you can use the keyboard's own microphone.
- **Listen to it.** Turn on **Read out loud** and the Chef speaks its answers and step tips while you cook. Or tap **Listen** under any answer.
- **Cook hands-free.** Turn on **Hands-free** and tap the microphone once. After each answer is read out, it listens for your next question. Say "stop" to finish.
- **Set timers.** Tap the timer on a step, or tell the Chef "set a timer for 10 minutes". Several can run at once. Keep the cookbook open so they can ring.
- **Keep the screen on.** It stays on while you're in a recipe or the Chef, where the browser allows it. Where it doesn't, the recipe shows the phone setting to change.
- **Add recipes from screenshots.** The Chef reads a screenshot, photo or pasted text and fills in the recipe. You check it before it's saved.
- **Cook from it.** Scale servings, tick off ingredients and steps, and get a tip for any step.
- **Teach it.** House rules (allergies, equipment, how you like to cook) are followed every time.

## Make your own

You need a Claude account. Your copy is separate from everyone else's: your own recipes, your own rules, and the Chef runs on your own Claude plan.

Paste this into Claude Code (on the web at claude.ai/code, in the desktop app, or in a terminal):

```
Set up my own copy of the cookbook at https://github.com/mitchelljharbaugh-cell/kitchen-table-cookbook

Download it, read its CLAUDE.md, and follow the setup steps there. Create it as a new private artifact in my account, then walk me through putting it on my phone's home screen.
```

Then open your link and tap **Add Mitch's recipes** to start with a few, or add your own from a screenshot. Yours are listed separately, under **My recipes**. The first time you use the Chef, Claude asks for permission. Allow it.

**No Claude Code?** Download `index.html` and `capabilities.json`, attach both to a chat with Claude, and say: "Make this index.html an artifact exactly as it is, and declare the capabilities in capabilities.json."

## Put it on your home screen

Do this as part of setup: it's what makes the cookbook feel like an app. The cookbook shows these steps too, under **Put this on your home screen**.

**iPhone**

1. Open your cookbook in Safari or Chrome.
2. Tap Share (in Chrome it's in the address bar), then **Add to Home Screen**.
3. Name it **Kitchen Table**. If you see **Open as Web App**, turn it off. With it on, the icon may open Claude's home page.
4. Tap **Add**, then try the icon.

**iPhone, with the chef icon**

1. Open your cookbook on your phone, tap **Show me how**, then **iPhone, with the chef icon**. Touch and hold the icon to save it to Photos (it's also `icon.png` here).
2. Copy your cookbook's link.
3. In the **Shortcuts** app, tap **+**, add the **Open URLs** action and paste the link.
4. Open the shortcut's details (the **i** button), then tap **Add to Home Screen**.
5. Tap the icon, choose **Choose Photo**, pick the saved icon, name it **Kitchen Table** and tap **Add**.

**Android:** in Chrome, tap the three dots, then **Add to Home screen**. Choose **Create shortcut** if asked.

**Mac or Windows:** open the cookbook in the Claude desktop app, then choose **Install as app** from its title menu.

## Change it

Everything is in `index.html`; there is no build step.

| To change | Look for |
| --- | --- |
| What the Chef knows and how it teaches | `CHEF_TRAINING` |
| Lessons and reference cards | `LESSONS`, `REFS` |
| The shared recipes and their heading | `STARTER_RECIPES`, `SHARED_NAME` |
| Colors | `:root` at the top of the styles |

Opened outside Claude, the cookbook still works, but recipes stay in that one browser and the Chef is off.
