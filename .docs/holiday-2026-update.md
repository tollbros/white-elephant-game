# Holiday 2026 white elephant update

Use this guide to apply the same updates to another group's white elephant game. This repository is a reference for the implementation, but the other repositories may differ. Inspect their existing code and deployment setup before copying changes.

## What to prepare

- An attendee spreadsheet with one player name per row.
- A gift spreadsheet with a product name and product URL per row.
- One product image per gift. If the URLs point to public Amazon pages, obtain the matching product images from those pages and verify each image against the product name and link.

Keep the spreadsheets and any working image index in `.dev.local/` if the target repo ignores that directory. In this repo, the source files were `White_Elephant_Attendees.xlsx` and `Amazon_Cart.xlsx`. Files in `.dev.local/` are not deployed, so copy the images needed by the app into the project itself.

Check the attendee list for duplicate names and confirm that the gift list has enough gifts for everyone; ideally, use one gift per player. The game identifies players by name, so each player needs a distinct display name. Resolve missing names, links, or images before proceeding.

## Update the players and gifts

In this repo, both lists live in `src/config/gameData.js`:

1. Replace `basePlayers` with the attendee names, preserving the names and spelling from that group's spreadsheet. Player order is shuffled when a new game starts.
2. Replace `giftsData` with the group's products. Give each gift a unique numeric `id`, its product `name`, the correct product `link`, and an `imageFile`.
3. Copy each matching image to `src/images/`. The `imageFile` value must exactly match the filename, including capitalization and extension. Use unique filenames so older images cannot be mistaken for the new gifts. The current app imports `.jpg`, `.jpeg`, `.png`, and `.svg` files from that folder.
4. Keep `totalGifts` calculated from `giftsData.length`. Cross-check every name, URL, and image against the source spreadsheets. The old image files need not be removed unless the target repo's owner wants them cleaned up.

For example:

```js
export const basePlayers = ["Alex Example", "Taylor Example"];

export const giftsData = [
  { id: 1, name: "Example Gift", link: "https://example.com/product", imageFile: "01-example-gift.jpg" },
  // Add the remaining gifts here.
];

export const totalGifts = giftsData.length;
```

Use real product links and one matching image for each gift. Do not reuse these example names as actual event data.

## Add local saving and reset

The implementation in `src/WhiteElephantGame.jsx` is the reference for these changes. Port the relevant changes into the other repo's game component, adapting them to its existing rules and layout instead of overwriting group-specific features.

- Restore a saved game from `localStorage` on initial load. Save the shuffled player order, current turn, unwrapped gift IDs and owners, player whose gift was stolen, steal counts, most recently stolen gift, final-pick state, and whether the game has ended.
- Rebuild saved gift details from the current configured gifts using their IDs, so image URLs and links come from the deployed app. Keep gift IDs stable for the duration of an event.
- Save progress whenever game state changes. Show a visible warning if browser storage is unavailable or saving fails.
- Add **Reset Game** at the bottom of the game and results views. Ask for confirmation; cancel must preserve progress, and confirm must start a fresh game with a newly shuffled player order and cleared gifts, steals, turns, and results.
- Restore the results view after reopening a completed game. Keep the existing results export where present. This repo's summary exports CSV and JSON with player, gift, and product link; CSV values are quoted and embedded quotes escaped.

**Give each group a unique storage key.** This repo uses `white-elephant-game-v1`. Browser storage is scoped to the website origin, not the URL path, so separate GitHub Pages repos under the same `github.io` host can otherwise read and overwrite each other's games. Use a distinct key for every group, such as `white-elephant-marketing-2026-v1`, including during local testing when apps share `localhost`. Changing a key later starts a separate saved game under the new key.

Local storage allows a static deployment; it does not synchronize participants. Run the event from one organizer's browser and device. Refreshing or reopening that browser on the same site restores progress, but another browser or device has its own game. Clearing site data or using private browsing can remove the save. Avoid running the same game in multiple tabs, since their saves can overwrite one another.

Before replacing a group's player or gift lists, export any results that need to be kept. Existing saves may refer to the old players and gift IDs; after the update, use **Reset Game** on the event browser to start the new event. Reset discards the saved results.

## Verify before the event

From the target repository, install its dependencies and start the app using its documented commands. For this repo:

```bash
npm ci
npm start
```

Run a complete test game on the intended browser and check:

1. The correct people and number of wrapped gifts appear. Unwrap gifts and verify the product names and images match their links.
2. Refresh or close and reopen the page during play. The current player, order, gift ownership, and steal counts should be preserved. Repeat after a gift is stolen and the displaced player is choosing another gift.
3. Cancel the reset confirmation and verify nothing changes. Confirm reset and verify the new game remains reset after a refresh.
4. Play through the final pick, including a keep or swap, and confirm the summary lists every person with the correct gift. Reopen the page and verify the completed summary returns.
5. Download the CSV and open it to check all player, gift, and link values, including names containing commas or quotes. Check JSON as well if it is offered.
6. Reset the test game and confirm the event browser is ready for the real game. Export any results you want to retain before resetting.

Build the target repo using its documented build command; here it is:

```bash
npm run build
```

## Deploy

Follow the target repository's own deployment instructions and verify its `homepage` or equivalent base path points to the correct group site. In this repo, `.github/workflows/deploy.yml` is configured to build and run `npm run deploy` when changes are pushed to `main`, including a merged pull request. Check the GitHub Actions run and live site to confirm that deployment actually succeeds. The README also documents running `npm run deploy` manually; that command builds and publishes the local checkout. Do not assume every group's repo uses the same publishing process.

After deployment, open the actual group URL in the organizer's intended browser. Confirm the updated players and gifts are present, local saving works on that URL, the storage key is group-specific, and any test game is reset before the event starts. Local development and the deployed site use different browser storage, so a local test save does not become the deployed event's save.
