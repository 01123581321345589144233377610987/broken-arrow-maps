# Broken Arrow Maps

[**Open the interactive map**](https://01123581321345589144233377610987.github.io/broken-arrow-maps/) · [**Download the latest map viewer (ZIP)**](https://github.com/01123581321345589144233377610987/broken-arrow-maps/releases/latest/download/Broken_Arrow_Maps_GitHub.zip) · [Release notes](https://github.com/01123581321345589144233377610987/broken-arrow-maps/releases/latest)

## Use the map online

Choose a map, then select **Units** to place a formation or **Vision** to check a sight line. The viewer reads replay and plan files locally in your browser.

### Join a shared map

Open your host's GitHub Pages invite, or choose **Units → Join room** and paste the link. You only need a browser. Place units, drag markers or change their facing. Everyone with the invite can edit the roster.

The host runs the separate MapCombat online launcher and keeps it open. The temporary Cloudflare connection carries unit placements and edits. Your zoom, targets, weapon selections, sketches, smoke and building edits stay local. Use **Save plan** to keep a copy before leaving. If the host restarts, ask for a new invitation.

### Compare weapons

1. In **Units**, place units on opposing teams and select the shooter's game icon.
2. Under **Against**, choose a placed enemy. Standard targets only show coverage.
3. Under **Weapon**, pick a gun and round to see damage from one landed hit, estimated HP lost in 10 seconds and time to kill (TTK). **Auto · All weapons** combines eligible weapons.

Estimates assume stationary units at full health. Move either unit or turn the target to compare positions and armor. A dash means the model could not reach a kill within 180 seconds.

Units and replays use game icons only. Tap a group to select a member. The offline release may be older than the live viewer.

## Use the maps offline

1. Download `Broken_Arrow_Maps_GitHub.zip` under **Assets** on the release page.
2. Extract the entire ZIP into one folder. Keep the `maps`, `layers`, `vision` and `heat` folders beside `index.html`.
3. Open `index.html` in a modern browser. The viewer runs offline.

## Explore and plan

- Inspect terrain on 23 maps, measure distances and draw elevation profiles.
- Place units on either team and compare estimated ground, light AA and heavy AA coverage. Select a unit to highlight its range.
- See where units took hits, where shots came from and where the most value was lost. Separate maps show where artillery, mortar vehicles and long-range SAMs usually parked. Point at or tap a spot for the number of matches behind it. Areas with fewer than five matches stay blank, and maps with few matches have little or no data.
- Open a compatible replay ZIP locally to review a match. No replays are bundled.
- Run **Replay audit** on an open replay to find moments worth watching. [How to use it](docs/README.md#replay-audit). Findings are reasons to watch the replay, never proof of cheating. A clean result does not prove fair play. Do not use it to accuse or harass anyone.

See the [viewer guide](docs/README.md) for controls and limitations.
