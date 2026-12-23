# Gym Progress

A phone-friendly strength and calisthenics tracker in a single HTML file. Log sets at the gym, then see your lifts, volume and progress on charts. There is no account, no server and nothing to install.

![Dashboard](screenshots/dashboard.png)

## What it does

- **Dashboard**: top-weight and volume trends for any exercise, with combined squat, bench and deadlift lines. Optional bodyweight-adjusted scores (DOTS, Wilks, lift ÷ bodyweight).
- **Summary**: a recap of any workout with new personal records, movement split and consistency, plus a shareable image.
- **Best Lifts**: your heaviest sets and estimated 1RMs by movement.
- **Cali**: weighted pull-up and dip trends, plus a banded muscle-up table that ranks each band by your best set.
- **Log**: add sets, import from a spreadsheet (CSV or pasted rows), and back up or restore your data.

## Your data stays on your device

Workouts are saved in your browser's local storage. Nothing is uploaded anywhere. That also means data does not sync between devices, so use **Export backup** in the Log tab to move to a new phone or computer, and every so often to keep a copy. Clearing your browser's site data deletes your workouts.

## Use it

Open the live page, or download `index.html` and open it in any browser. Tap **Load sample data** in the Log tab to explore with made-up training.

To host your own copy, enable GitHub Pages on this repository (Settings, Pages, deploy from the `main` branch root).

## Import format

Paste or upload rows with these columns, tab or comma separated, header row optional:

`Date, Workout Day, Exercise, Sets, Reps, Weight, [Volume], Notes`

Every set counts the same, so there is no set type to enter. Bodyweight movements use a weight of 0. If your spreadsheet still has a Set Type column between Exercise and Sets, it is accepted and ignored.

## Band notes (muscle-ups)

The Cali tab reads the band from each set's notes: green, black or "heavy" is the heaviest band, blue or "medium" is medium, pink is medium-light, pink plus white is its own level, and yellow, white or "light" is light. Green or black stacked with another band is not counted. Less assistance is better.

## License

MIT
