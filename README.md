# Coaches Corner data

Schedule and league standings for the Coaches Corner iPhone app (Team Lynx 9/10 and Team Dream 7/8, Pelican Park).
The app downloads `data.json` each time it opens.

`data.json` is written by a script from the two pages, by the daily sync task.
Do not edit it by hand. It holds only what the public Parents Page already shows: the league
standings, each game's number, start time and court, and that page's schedule (games with opponent and
home or away, practices, final scores). No names, notes or scouting.

`reminders.json` is the wording of the parents' GroupMe reminders: one wording for game days, one for
practices, and dated one-off notes per team. It is written by the app's Reminders screen and read each
morning by the reminder task. Words in curly brackets, like `{time}`, are filled in from the calendar.
