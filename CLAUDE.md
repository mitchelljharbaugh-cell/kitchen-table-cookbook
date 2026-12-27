# The Kitchen Table

A single-file Claude artifact (`index.html`, no build step) and the capabilities it declares (`capabilities.json`).

## When someone asks to set up their cookbook

They may not be technical: do the steps yourself, and keep explanations short.

1. Get this repository's files if you don't have them (a plain `git clone` of the public address; no GitHub account needed). Publish `index.html` from disk as a new, private artifact in their account, unchanged unless they ask for changes. Do not push anything to this repository.
2. Declare the capabilities exactly as in `capabilities.json`. Without `db` nothing is saved to the account; without `sample` the Chef is off. `dictation` and `speech` run the microphone button. `tts` reads answers in a Claude voice; without it the page uses the device's own voice. If you have no tool that publishes artifacts, say so and point them to the "No Claude Code?" steps in the README.
3. Give them the link on a line of its own, and ask them to open it on their phone.
4. Get it onto their home screen. Setup isn't finished until this is done, because people don't come back to a page buried in their artifacts. Ask which phone they have, then give only that phone's steps from the README, one short list. On an iPhone, start with the Safari or Chrome steps, and offer the chef icon version if they want a nicer icon. Ask them to tell you when the icon opens the cookbook, and help if it doesn't.
5. Suggest one first thing to do: add a recipe from a screenshot, or ask the Chef what to cook tonight.

Leave the database empty: the page offers the shared recipes ("Mitch's recipes") itself. Recipes the person adds go under "My recipes".

## When changing the page

- `snap.docs` holds query results. A snapshot is not an array.
- Never write to the database on load, except the one-time move of recipes saved by older versions (`moveOldRecipes`).
- Keep the localStorage keys and recipe ids: people have data under them.
- Recipes, Chef answers and links are untrusted text: `escapeHtml` or `textContent`.
- Keep temperatures in `CHEF_TRAINING` and `REFS` matched to the USDA chart linked in the page.
- The only recipes in this repository are the shared ones in `STARTER_RECIPES`. Everyone else's belong in their own database. An id in that list is what puts a recipe under `SHARED_NAME`.
- The microphone's `start()` must run straight from a tap, with nothing awaited before it.
- Allowing `speech` makes Claude reload the page. `RESUME_KEY` and the `talk` field in `keepWork` bring the person back to the talk space; keep both.
- Timers are saved as end times and only ring while the page is open. Never tell people they ring on a locked phone.
- `icon.png` and `APP_ICON` in the page are the same picture; change both.
- Check at 360px wide, at iPhone size and on desktop.
