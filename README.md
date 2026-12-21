# Sortd!

A pastel daily planner that runs in your browser. Build a routine that repeats, keep a to-do list with priorities, tick things off as you go, and get calendar reminders on your phone.

Everything is in one HTML file. There's no build step, no framework, no server and no account.

## What it does

**Today**
- Your day is split into Morning, Midday, Afternoon, Evening and Any time, each with its own colour.
- A week strip lets you jump between days. A dot under each day shows whether it was partly or fully done.
- Each part of the day shows as Now when its time comes, and as Running late once the next part starts.
- Ticking a task records the time you did it.
- To-dos that are due today, or overdue, appear here until you tick them off.
- The quick add box adds a to-do for the day you're looking at.

**Routine**
- Add tasks that repeat every day, on weekdays, on days you choose, every few days, or a number of times a week.
- A times-a-week task (for example, gym 3 times a week) shows every day until you've hit that week's target.
- Each task can have a note, a set time, a start date and an end date.
- Settings live at the bottom of this tab: when each part of the day starts, calendar reminders, and your name for the greeting.

**To do**
- One-off things, grouped by High, Medium and Low priority.
- Drag the dotted handle to reorder a list, or focus the handle and use the up and down arrow keys. Today shows due to-dos in the same order.
- Tap a list's heading to minimise it. This is remembered on that device.
- Each to-do can have a due date, notes, links, phone numbers and up to 8 photos.
- Ticked items move to a Done section that you can clear.

**Progress**
- This week's routine completion, days with everything done, your longest run going, and to-dos ticked off this week.
- A 4-week calendar shaded by how much you got done.
- A strip for each habit showing done, missed and not-due days, with your current run, best run and hit rate.

**Celebrations**
- Ticking something draws the tick, pops the circle and throws a small burst of confetti. On Android phones it also gives a short buzz.
- Finishing a part of the day or your due to-dos makes that card bounce and shows a message, such as "Morning sorted!".
- Finishing everything for the day rains confetti and shows "All sorted for today!".
- Streak milestones (3, 5, 7, 10, 14, 21 and 30 days in a row, and more) get their own message.
- Ticked to-dos slide out of their list on the To do tab.
- If your device has reduce motion turned on, the movement and confetti are switched off. The messages still appear.

It works in light and dark mode and is designed for phones first.

## Calendar reminders

A web page can't send notifications while it's closed, so Sortd! uses your phone's calendar for reminders instead.

On the Routine tab, under **Calendar reminders**:
1. Choose what to include: routine tasks, to-dos with a due date, or both.
2. Choose when the alert goes off: at the time, 5 minutes before or 15 minutes before.
3. Choose a time for Any time tasks and to-dos, which don't have a time of their own.
4. Tap **Save calendar file**. You get a file called `sortd-reminders.ics`.

**What goes in the file**
- Routine tasks become repeating events at their set time, or at the start of their part of the day.
- Times-a-week tasks get one reminder each Monday.
- To-dos with a due date today or later become one-off events.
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
- Ticking something off in Sortd! doesn't silence its calendar alert.
- Google Calendar may ignore the alerts in the file and use its default notifications instead.
- Downloads from a Home Screen web app can be unreliable on some phones. If nothing happens, open Sortd! in Safari and save the file there. On phones that support it, the **Share…** button sends the file straight to the share sheet instead.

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

- Tasks, ticks, to-dos and settings are saved in `localStorage`.
- Photos are saved in IndexedDB, after being shrunk to a maximum of 1600 px on the longest side.

This means:
- Nothing is sent to a server. Your list stays on your device.
- It **doesn't sync** between devices or browsers. Your phone and laptop each keep their own copy.
- Clearing your browser's site data deletes it, and there's no export or backup yet.

## Project structure

```
index.html              The whole app: markup, styles and script
manifest.webmanifest    Name, colours and icons for Add to Home Screen
icons/
  icon-192.png          App icon
  icon-512.png          App icon, also used as the maskable icon
  apple-touch-icon.png  iPhone and iPad Home Screen icon
.gitignore
README.md
```

## Technical notes

- Fonts are Bricolage Grotesque and Nunito, loaded from Google Fonts. Without a connection, it falls back to system fonts.
- There are no other external files or libraries. Animations use CSS and the Web Animations API.
- Data is stored under the `localStorage` key `rinse-repeat-routine-v1`, a leftover from the app's earlier name. Changing it would lose data that's already saved.
- Minimised lists are stored under `sortd-folded`, and photos in the IndexedDB database `sortd-photos`.
- Routine tasks repeat by these rule types: `daily`, `weekdays`, `days`, `every` and `weekly`. The calendar file turns them into standard `RRULE`s.
- Each to-do has a `priority` (`high`, `med` or `low`), an optional `due` date, and `links`, `phones` and `photos` lists.
- A to-do's place in its list comes from its `order` number, which is set when you drag it. Until then, it uses the time it was added, so new to-dos go to the bottom.
- Weeks run Monday to Sunday.

## Known limits

- Reminders come from the calendar file, so they don't change until you save and add it again.
- No sync between devices.
- No export or import of your data yet.
- The **Call** button on a phone number depends on your device allowing `tel:` links. **Copy** always works.

## Licence

No licence has been chosen yet. Until one is added, all rights are reserved by the author.
