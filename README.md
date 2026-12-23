# Gym Progress

A phone-friendly strength and calisthenics tracker in a single HTML file. Log sets at the gym, then see your lifts, volume and progress on charts. There is no account, no server and nothing to install.

![Progress](screenshots/dashboard.png)

## What it does

- **Progress**: your best for any lift, a barbell loaded with the plates for it, and a chart drawn as a climb with a flag on your best. Includes combined squat, bench and deadlift DOTS, volume per workout, and a map of the muscles you trained.
- **Summary**: a recap of any workout with new bests, muscles worked and your streak, plus an image to share.
- **Best lifts**: tap a muscle on the body to see your best sets for it, or search any exercise. Filter everything by year.
- **Cali**: weighted pull-ups and dips, most reps in one set, and muscle-ups ranked by band.
- **Log**: recent exercises first, filled in from your last session, with plus and minus buttons and undo.
- **Settings**: dark or light look, bodyweight, backup and restore, and spreadsheet import (CSV or pasted rows).

## Your data stays on your device

Workouts are saved in your browser's local storage. Nothing is uploaded anywhere, and data does not sync between devices.

- **Do not log in a private or incognito tab.** The browser erases everything when you close it.
- On an iPhone, open the page in Safari and choose Share, then Add to Home Screen. Always log from that icon, because it keeps its own data, separate from the Safari tab.
- Use **Download backup** in Settings every so often, and **Restore backup** to move to a new phone or computer. Clearing your browser's site data deletes your workouts.

## Use it

Open the live page, or download `index.html` and open it in any browser. Tap **Load sample data** in Settings to explore with made-up training.

To host your own copy, enable GitHub Pages on this repository (Settings, Pages, deploy from the `main` branch root).

## Import format

Paste or upload rows with these columns, tab or comma separated, header row optional:

`Date, Workout Day, Exercise, Sets, Reps, Weight, [Volume], Notes`

Every set counts the same, so there is no set type to enter. Bodyweight movements use a weight of 0. If your spreadsheet still has a Set Type column between Exercise and Sets, it is accepted and ignored.

## Band notes (muscle-ups)

The Cali tab reads the band from each set's notes: green, black or "heavy" is the heaviest band, blue or "medium" is medium, pink is medium-light, pink plus white is its own level, and yellow, white or "light" is light. Green or black stacked with another band is not counted. Less assistance is better.

## License

MIT
