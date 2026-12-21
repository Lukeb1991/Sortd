# Sortd!

A pastel daily planner that runs in your browser. Build a routine that repeats, keep a to-do list with priorities and checklists, tick things off as you go, keep your streak alight, and get calendar reminders on your phone. It works offline once you've opened it, and you can back everything up to a single file.

The whole app is one HTML file, plus a small offline helper, icons and fonts. There's no build step, no framework, no server and no account.

## What it does

**Today**
- Your day is split into Morning, Midday, Afternoon, Evening and Any time, each with its own colour.
- A week strip lets you jump between days. A dot under each day shows whether it was partly or fully done.
- Tap the date next to the day's name to swap the week strip for a full month calendar. Pink dots mark days with to-dos due. Sortd! remembers which view you last used.
- The flame at the top is your day streak: how many days in a row you've finished your whole routine. It's grey until today's routine is done, then it lights up. Tap it to see your streaks.
- Each part of the day shows as Now when its time comes, and as Running late once the next part starts.
- Ticking a task records the time you did it. Tasks you've done 2 or more times in a row show their own flame and count.
- To-dos that are due today, or overdue, appear here until you tick them off.
- The quick add box adds a to-do for the day you're looking at.

**Swipe actions**
- Swipe a task or to-do right to tick it off. Swipe a ticked one right to undo it.
- Swipe a routine task left to skip it that day. Swipe it left again to undo the skip.
- Swipe a to-do left to move it to tomorrow. If it's already due tomorrow or later, it moves one more day.
- Tapping still works as before, and the tick boxes work with a keyboard and screen readers.

**Skip a day**
- If you're ill or away, skip a task, or the rest of the day, and your streaks stay safe.
- Skip one task by swiping it left, or tap its pencil and choose **Skip it**.
- Skip everything left on a day with **Skip the rest** at the bottom of Today. You can do this for future days too, for example when you're going on holiday. **Undo skips** brings them back.
- Skipped tasks don't count towards your progress, and don't break a streak. Ticking a skipped task un-skips it.

**Routine**
- Add tasks that repeat every day, on weekdays, on days you choose, every few days, a number of times a week, or monthly.
- A times-a-week task (for example, gym 3 times a week) shows every day until you've hit that week's target.
- Monthly tasks can be on a date (for example, the 1st, or the last day) or on a weekday (for example, the second Tuesday, or the last Friday). Handy for bills and bins. If you pick the 29th, 30th or 31st, it falls on the last day of shorter months. The editor shows the next 3 dates so you can check it.
- Each task can have a note, a set time, a start date and an end date.

**To do**
- One-off things, grouped by High, Medium and Low priority.
- Type in the box and tap **Add** for a quick to-do, or tap **More options** to add a due date, checklist and the rest before saving.
- A search box appears once you have 5 or more to-dos. It looks through titles, notes, checklist items, links and phone numbers, including minimised lists.
- Drag the dotted handle to reorder a list, or focus the handle and use the up and down arrow keys. Today shows due to-dos in the same order.
- Tap a list's heading to minimise it. This is remembered on that device.
- Each to-do can have a due date, notes, a checklist (up to 50 items), links, phone numbers and up to 8 photos.
- A to-do with a checklist shows a progress bar like "2 of 5" on Today and on the To do tab. Tap it to open the list and tick items off without opening the to-do.
- Ticked items move to a Done section that you can clear.

**Progress**
- Your day streak and best day streak, with this week's days marked: lit, missed, skipped or nothing due.
- This week's routine completion, days with everything done, your longest habit run, and to-dos ticked off this week.
- A 4-week calendar shaded by how much you got done.
- A strip for each habit showing done, skipped, missed and not-due days, with your current run, best run and hit rate.

**Settings**

Tap the sliders button at the top of any tab. It has:
- **Backup:** save and restore a backup file.
- **Colours:** choose an accent colour (Ink, Grape, Ocean, Forest, Berry or Tangerine) for buttons, the selected day and the tab bar, and a pastel for each part of the day from 10 options. Each has a matching dark mode version. **Reset colours** goes back to the defaults.
- **Calendar reminders:** save your routine and to-dos as a calendar file.
- **Times of day:** when each part of the day starts.
- **Your name:** used in the greeting on Today.
- **About:** whether Sortd! is ready to work offline, and whether your browser has agreed to keep its data.

**Celebrations**
- Ticking something draws the tick, pops the circle and throws a small burst of confetti. On Android phones it also gives a short buzz.
- Finishing a part of the day or your due to-dos makes that card bounce and shows a message, such as "🌅 Morning sorted!".
- Finishing your whole routine lights the flame, with a burst of sparks and a message such as "🔥 5-day streak!". Day streaks of 7, 14, 21, 30 and more get a 🏆.
- Finishing everything for the day rains confetti and shows "🎉 All sorted for today!".
- Habit milestones (3, 5, 7, 10, 14, 21 and 30 in a row, and more) get their own message.
- Ticking off the last item in a checklist shows "Checklist done".
- Ticked to-dos slide out of their list on the To do tab.
- If your device has reduce motion turned on, the movement and confetti are switched off. The messages still appear.

**How streaks count**
- A habit's streak counts the days in a row it was due and you ticked it. Days it isn't due, and days you skipped it, are passed over.
- The day streak counts days in a row where every routine task due that day was ticked. Times-a-week tasks and to-dos don't count towards it. Days with nothing due, or where everything was skipped, are passed over.
- Today never breaks a streak while it's still in progress.

It works in light and dark mode and is designed for phones first.

## Calendar reminders

A web page can't send notifications while it's closed, so Sortd! uses your phone's calendar for reminders instead.

In **Settings**, under **Calendar reminders**:
1. Choose what to include: routine tasks, to-dos with a due date, or both.
2. Choose when the alert goes off: at the time, 5 minutes before or 15 minutes before.
3. Choose a time for Any time tasks and to-dos, which don't have a time of their own.
4. Tap **Save calendar file**. You get a file called `sortd-reminders.ics`.

**What goes in the file**
- Routine tasks become repeating events at their set time, or at the start of their part of the day. Monthly tasks repeat on the same date or weekday each month.
- Times-a-week tasks get one reminder each Monday.
- To-dos with a due date today or later become one-off events. Their checklist goes in the event's notes.
- Overdue and ticked-off to-dos aren't included.
- Times are local, so reminders follow whatever time zone your phone is in.

**Adding it on an iPhone**
1. In the Calendar app, tap **Calendars**, then **Add Calendar**, and make one called Sortd!. This keeps your reminders together.
2. In Sortd!, tap **Save calendar file**.
3. Open the file. In Safari, tap the downloads arrow in the address bar, then the file. Or find it in the Files app under Downloads.
4. Tap **Add All** and choose the Sortd! calendar.

**Things to know**
- The file is a snapshot, so save and add it again after you change your routine. Each event has a fixed id, so Apple Calendar should update matching reminders rather than duplicate them.
- Tasks you've deleted stay in your calendar until you delete them. To start clean, delete the Sortd! calendar and add the file again.
- Ticking or skipping something in Sortd! doesn't silence its calendar alert.
- Google Calendar may ignore the alerts in the file and use its default notifications instead.
- Downloads from a Home Screen web app can be unreliable on some phones. If nothing happens, open Sortd! in Safari and save the file there. On phones that support it, the **Share…** button sends the file straight to the share sheet instead.

## Backup and restore

Everything in Sortd! lives in your browser, so save a backup now and then.

**Saving a backup:** in **Settings**, under **Backup**, tap **Save backup**. You get a file called something like `sortd-backup-2026-12-21.json`, with your routine, ticks, skips, to-dos, settings, colours and (if ticked) photos. On iPhone, save it somewhere safe like iCloud Drive. On phones that support it, **Share…** opens the share sheet instead.

**Restoring:** tap **Restore from a backup** and choose the file. Sortd! shows when the backup was saved and what's in it, then asks before replacing anything. Restoring **replaces** everything on that device. It doesn't merge.

You can use the same steps to move Sortd! to a new phone or another browser.

If you haven't saved a backup yet after a few days of use, or your last one is more than 2 weeks old, Today shows a gentle reminder. **Not now** hides it for a week.

## Offline

Once you've opened Sortd! with a connection, it keeps a copy of itself on your device and opens without signal. When you're online, it always fetches the latest version. If the connection is slow, it falls back to the saved copy after 3 seconds.

Offline use only works when Sortd! is opened from a web address such as GitHub Pages, not from a file on your computer. **Settings → About** shows whether it's ready.

## Running it

**On your computer:** download the repo and open `index.html` in a browser.

Some browsers limit saving from files opened straight from disk. If anything doesn't save, run a small local server from the repo folder instead:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000.

**On GitHub Pages:**
1. Push the repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then pick your main branch and the `/ (root)` folder.
4. After a minute or two, your site appears at `https://<your-username>.github.io/Sortd/`.

**On your phone:** open the GitHub Pages address in Safari, tap **Share**, then **Add to Home Screen**. It opens full screen with its own icon.

## Where your data is saved

Everything is saved **in the browser on that device**:

- Tasks, ticks, skips, to-dos and settings (including your colours) are saved in `localStorage`.
- Photos are saved in IndexedDB, after being shrunk to a maximum of 1600 px on the longest side.

This means:
- Nothing is sent to a server. Your list stays on your device.
- It **doesn't sync** between devices or browsers. Your phone and laptop each keep their own copy.
- Clearing your browser's site data deletes it, so save a backup now and then (see above).

## Project structure

```
index.html              The whole app: markup, styles and script
sw.js                   Offline helper (service worker)
manifest.webmanifest    Name, colours and icons for Add to Home Screen
fonts/
  bricolage-grotesque.woff2
  nunito.woff2
  OFL-Bricolage-Grotesque.txt   Font licence
  OFL-Nunito.txt                Font licence
icons/
  icon-192.png          App icon
  icon-512.png          App icon, also used as the maskable icon
  apple-touch-icon.png  iPhone and iPad Home Screen icon
.gitignore
README.md
```

## Technical notes

- The fonts are Bricolage Grotesque and Nunito (Latin character set), stored in `fonts/`. Both are under the SIL Open Font License, and their licence files must stay with them.
- Nothing loads from other websites. Animations use CSS and the Web Animations API.
- `sw.js` keeps the files listed in `ASSETS` on the device. **If you change any file other than `index.html`, change `CACHE` in `sw.js`** (for example to `sortd-v2`) so phones pick up the new version. Changes to `index.html` are picked up automatically when online.
- A backup is a JSON file with the app's data and, optionally, photos encoded as text, so backups with lots of photos can be several MB.
- Data is stored under the `localStorage` key `rinse-repeat-routine-v1`, a leftover from the app's earlier name. Changing it would lose data that's already saved.
- Minimised lists are stored under `sortd-folded`, the week or month choice under `sortd-calview`, whether you've swiped yet (which hides the swipe tip) under `sortd-swiped`, and photos in the IndexedDB database `sortd-photos`.
- Routine tasks repeat by these rule types: `daily`, `weekdays`, `days`, `every`, `weekly` and `monthly`. A monthly rule has `mode` `date` (with `md`, 1 to 31, or -1 for the last day) or `weekday` (with `ord`, 1 to 4 or -1 for the last, and `wday`, 0 for Sunday to 6). The calendar file turns them into standard `RRULE`s. A 29th, 30th or 31st becomes `BYMONTHDAY=28,...;BYSETPOS=-1` so it lands on the last day of shorter months.
- Ticks are saved per day under `logs[date].t`, and skips under `logs[date].s`.
- Your colour choices are in `prefs.colors`. They're applied by a small `<style id="theme-custom">` that overrides the colour tokens for light and dark mode.
- Each to-do has a `priority` (`high`, `med` or `low`), an optional `due` date, and `items` (the checklist), `links`, `phones` and `photos` lists.
- A to-do's place in its list comes from its `order` number, which is set when you drag it. Until then, it uses the time it was added, so new to-dos go to the bottom.
- Weeks run Monday to Sunday.

## Known limits

- Reminders come from the calendar file, so they don't change until you save and add it again.
- No sync between devices. You can move your data with a backup file.
- Backups are manual. Sortd! reminds you, but it can't save one for you.
- The **Call** button on a phone number depends on your device allowing `tel:` links. **Copy** always works.
- In Safari, starting a swipe at the very left edge of the screen can go back a page instead. Start the swipe on the row itself.

## Licence

No licence has been chosen yet. Until one is added, all rights are reserved by the author.
