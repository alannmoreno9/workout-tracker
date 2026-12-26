WORKOUT TRACKER - HARDENED PWA

FILES
index.html
styles.css
app.js
plan.json
manifest.webmanifest
sw.js
SECURITY.txt

DEPLOY TO GITHUB PAGES
Upload all files at the repository root. Once GitHub Pages is enabled, open the HTTPS Pages URL in Safari.

IPHONE
Safari > Share > Add to Home Screen.

DATA MODEL
- Editing a yellow weight field changes the current working value only.
- Save Today stores one workout snapshot for that calendar date.
- Saving again on the same date updates that same day's record.
- Progress compares the latest saved workout with the previous workout day and a saved workout from the previous calendar month when available.

BACKUPS
Use Backup/Export periodically. Browser/site data can be erased by device cleanup, Safari settings, or moving to a new phone.


VERSION 2
- Editable yellow Run/Stairs/Walk minute fields.
- Cardio saved in daily snapshots.
- Cardio D/D and M/M progress.
- Migrates existing v1 strength data automatically.


VERSION 3 UPDATE
- Progress now shows CARDIO PROGRESS and STRENGTH PROGRESS placeholders even before any workout history exists.
- This makes it clear from day one that both cardio minutes and lifting weights are being tracked.


VERSION 4 UPDATE
- Added custom Workout app icon for iPhone Home Screen and PWA installs.


VERSION 5 UPDATE
- Replaced the app icon with the dumbbell-only icon (multiple plates).


VERSION 6 UPDATE
- Added Body Weight tracking on the Home screen.
- Saves one scale weight per calendar day; saving again the same day updates that date.
- Progress now shows Body Weight day-over-day and month-over-month change.
- Data tab includes body-weight entries and deletion controls.
- Body-weight history is included in Backup/Import.
- Existing workout/cardio history and the dumbbell app icon remain intact.


VERSION 7 UPDATE
- Uses the final selected app icon: dark blue background with bright white dumbbell and three plates per side.
- Body Weight, Cardio Progress, Strength Progress, Backup/Import, and all prior tracking features remain unchanged.


VERSION 8 UPDATE
- Removed the blue Backup button from the top-right header.
- Backup functions now live only under Data:
  - Import backup
  - Export backup
- All other app features and saved-data behavior remain unchanged.


VERSION 9 FIX
- Fixed body-weight saving for installs migrated from older app versions.
- Body-weight storage is now normalized defensively before every save.
- Added a visible Home-screen status showing whether today's body weight is saved.
- All existing workout, cardio, progress, backup, and icon features remain unchanged.


VERSION 10 UPDATE
- Added automatic day-of-week workout scheduling.
- Monday: Chest + Biceps.
- Tuesday: Legs.
- Wednesday: Back + Triceps.
- Thursday: Legs.
- Friday: Shoulders + Traps.
- Saturday/Sunday: flexible make-up days; choose any weekday plan.
- Abs remains available every workout day.
- Added Traps with Bar Shrugs, Dumbbell Shrugs, and Cable Shrugs.
- Added MON-SUN day navigation with the current day selected automatically.
- Existing exercise/current values/history remain tied to the same workout/exercise IDs.
- Backup import now preserves Body Weight history.


VERSION 11 UPDATE
- Added a dedicated Cardio workout box to the daily schedule.
- Cardio now appears as its own Home-screen card every workout day.
- Monday: Chest + Biceps + Abs + Cardio.
- Tuesday: Legs + Abs + Cardio.
- Wednesday: Back + Triceps + Abs + Cardio.
- Thursday: Legs + Abs + Cardio.
- Friday: Shoulders + Traps + Abs + Cardio.
- Saturday/Sunday make-up schedules also include Cardio.
- Added a standalone Cardio workout page for easier daily cardio entry.


VERSION 12 UPDATE
- Removed the separate daily Abs and Cardio boxes from the Home schedule.
- Each day now shows one larger workout box for a cleaner layout.
- The daily workout box lists items in this order: Cardio, Abs, then the main workout(s).
- Tapping the day box opens a combined day view.
- The combined day view renders sections in this order: Cardio, Abs, then the scheduled workout(s).
- Save Today on the combined day view saves the full day’s workout parts together.


VERSION 13 UI CLEANUP
- Removed the large repeated day/workout hero card from Home.
- Removed the separate “Today’s workout” heading above the daily card.
- The selected weekday tab now provides the day context.
- Home now shows one clean workout card with Today’s Workout, Cardio, Abs, and the scheduled strength workout.
- Reduced repeated day/workout labels while preserving the same workout flow and saved data.


VERSION 14 ROTATING WORKOUT TIPS
- Added a rotating workout-specific coaching sentence directly below the weekday tabs.
- Tips are matched to the selected workout:
  - Chest + Biceps
  - Legs
  - Back + Triceps
  - Shoulders + Traps
- Each workout has a bank of 10 tips covering form, effort, control, and training best practices.
- The displayed tip changes automatically with the date so the same workout does not always show the same message.
- Weekend make-up days use the selected make-up workout’s tip bank.
- No workout history, body-weight data, or exercise values were changed.


VERSION 15 TIP ROTATION UPGRADE
- Split coaching tips by muscle group instead of combined day banks.
- Chest: 10 tips.
- Biceps: 10 tips.
- Legs: 20 tips.
- Back: 10 tips.
- Triceps: 10 tips.
- Shoulders: 10 tips.
- Traps: 10 tips.
- Chest + Biceps, Back + Triceps, and Shoulders + Traps each cycle through 20 total tips.
- Legs cycles through 20 total tips.
- Tip rotation now advances deterministically by workout week rather than random/date modulo selection, preventing early repeats.


VERSION 16 WEEKEND LAYOUT CONSISTENCY
- Moved the Saturday/Sunday make-up workout selector below the Body Weight card.
- Home now keeps the same top layout every day:
  weekday tabs -> rotating workout tip -> Body Weight.
- Weekend make-up controls appear after Body Weight instead of pushing it down.
- No workout history, body-weight data, tip rotation, or exercise values were changed.


VERSION 17 HOME CARD CONTEXT
- Added a “Last completed” line to the daily workout card.
- Added a visual completion bar to the daily workout card.
- Completion is based on the day’s high-level sections:
  - Cardio
  - Abs
  - Main workout block
- Added a tiny weekly counter showing how many workout days have been saved in the current week.
- No changes were made to workout history, body-weight data, exercise values, or tip rotation.


VERSION 18 UI CLEANUP
- Removed the redundant “Today’s Workout” heading from the daily workout card.
- Kept the small “Tap to start” cue in the top-right.
- No changes were made to workout history, completion tracking, tips, body weight, or exercise values.


VERSION 19 HEADER PROGRESS
- Moved the daily completion status into the top-right header next to Workout Tracker.
- Header now shows a compact completed/total count with a thin progress bar.
- Removed the large completion text and progress bar from the daily workout card.
- Kept Last completed and This week in the workout card.
- Progress still tracks Cardio, Abs, and the main workout block.
- No workout history, body-weight data, tips, or exercise values were changed.


VERSION 20 SLEEP TRACKING
- Added Sleep tracking below Body Weight.
- Enter Bedtime and Wake time.
- Uses a fixed 30-minute estimate to fall asleep.
- Optional sleep quality: Poor, Fair, Good, or Great.
- Automatically calculates estimated sleep duration.
- Saves one sleep record per calendar day.
- Progress shows latest sleep, recent history, and a 7-day average.
- Data tab supports sleep deletion.
- Sleep history is included in Backup/Import.


VERSION 21 SLEEP LABELS
- Kept the sleep labels concise:
  - Bedtime
  - Waketime
  - Sleeptime
- Clarified that each sleep record is saved to the wake-up date.
- Kept the fixed 30-minute estimate to fall asleep.
- No changes were made to workout history, sleep calculations, body weight, exercise values, or completion logic.


VERSION 22 SLEEP LABEL CONSISTENCY
- Changed the sleep note from “saved to wake-up date” to “saved to Waketime date”.
- No other sleep, workout, history, body-weight, or progress behavior changed.


VERSION 23 MORNING FLOW
- Reordered the Home screen morning flow:
  1. Sleep
  2. Body Weight
  3. Workout
- No sleep calculations, saved data, workout history, body-weight history, tips, or progress logic changed.


VERSION 24 15-MINUTE SLEEP TIMES
- Bedtime and Waketime now use 15-minute increments only:
  :00, :15, :30, and :45.
- Replaced minute-by-minute native time entry with quarter-hour selections for cleaner, faster logging.
- Existing saved times are rounded to the nearest 15 minutes when shown in the picker.
- Sleeptime calculation still subtracts the fixed 30-minute fall-asleep estimate.
- No workout, body-weight, progress, or backup behavior changed.


VERSION 25 SLEEP TIMING STANDARD
- Standardized all sleep timing to 15-minute increments.
- Bedtime and Waketime remain limited to :00, :15, :30, and :45.
- Changed the fixed estimated time to fall asleep from 30 minutes to 15 minutes.
- Sleeptime now subtracts 15 minutes from the Bedtime-to-Waketime interval.
- No workout, body-weight, progress, backup, or tip behavior changed.


VERSION 26 UPDATE RELIABILITY FIX
- Fixed stale iPhone/PWA caching that could keep an older app.js loaded after deployment.
- Added explicit v26 cache-busting to app.js and styles.css.
- Service worker now uses network-first loading with cached offline fallback.
- Service worker registration is explicitly versioned.
- Bedtime and Waketime remain 15-minute-only selectors (:00, :15, :30, :45).
- Fixed 15-minute fall-asleep estimate remains unchanged.


VERSION 27 DAILY COMPLETION = 5 ITEMS
- Updated the header progress from 3 daily items to 5.
- The five daily completion items are:
  1. Sleep saved
  2. Body Weight saved
  3. Cardio saved
  4. Abs saved
  5. Main workout block saved
- Header now starts at 0/5 and advances as each item is completed.
- The main workout block counts as one item even on split days such as Chest + Biceps.
- No saved history, sleep calculations, workout plan, body-weight data, or tip rotation changed.


VERSION 28 DAILY STRUCTURE
- Home is now ordered: Sleep, Body Weight, Cardio, Exercise.
- Cardio is a separate daily card.
- Cardio options: Run, Stairs, Walk, Box.
- Exercise contains Abs plus the scheduled strength workout.
- Header remains a 5-item daily completion tracker: Sleep, Body Weight, Cardio, Abs, Main Workout.
- Progress is now ordered: Sleep, Body Weight, Cardio, Exercise.


VERSION 29 INLINE CARDIO + TITLE CONSISTENCY
- Cardio minutes can now be entered directly on the Home screen.
- Run, Stairs, Walk, and Box each have their own yellow minutes input.
- Added a Save Cardio button directly inside the Cardio card.
- Cardio no longer requires opening a separate screen for normal daily entry.
- Saving Cardio immediately updates the daily completion counter.
- Standardized Home card titles so Sleep, Body Weight, Cardio, and Exercise use the same font size, weight, style, and color.
- No workout history, sleep calculations, body-weight data, tip rotation, or 0/5 completion logic changed.


VERSION 30 LABEL CLEANUP
- Replaced the Sleep helper note with:
  "Sleeptime includes 15 min to fall asleep automatically"
- Removed the descriptive text line under Body Weight on the Home screen.
- No workout logic, sleep calculation, cardio entry, body-weight saving, progress tracking, or history changed.


VERSION 31 SLEEP NOTE
- Shortened the Sleep helper note to:
  "Includes 15 min to fall asleep"
- No other behavior changed.


VERSION 32 BODY WEIGHT CLEANUP
- Removed the helper text under Body Weight.
- No other behavior changed.


VERSION 33 SMART WAKETIME DEFAULT
- Waketime now defaults to the device's current local time rounded to the nearest 15 minutes when no sleep entry has been saved for the day.
- The Waketime picker opens near the relevant time instead of starting from 12:00 AM.
- Bedtime remains blank until selected, because the current morning time is not a useful default for the prior night's bedtime.
- Existing saved sleep entries still load their saved Bedtime and Waketime values.


VERSION 34 PM-FIRST SLEEP TIMES
- Reordered Bedtime and Waketime choices so PM times appear first, followed by AM times.
- The order is 12:00 PM through 11:45 PM, then 12:00 AM through 11:45 AM.
- Waketime still defaults to the device's current local time rounded to the nearest 15 minutes when no Waketime has been saved.
- Existing saved Bedtime and Waketime values still load normally.


VERSION 35 SLEEP ENTRY NOTE
- Added a short note in the Sleep section:
  "Log both times at Waketime"
- Kept the helper note:
  "Includes 15 min to fall asleep"
- No sleep calculation or logging behavior changed.


VERSION 36 SLEEP FOOTNOTE
- Removed the two helper lines from the Sleep title area.
- Added one footnote directly under Sleeptime:
  "Total sleep time includes 15 minutes to fall asleep. Please log both times at Waketime."
- No sleep calculation or logging behavior changed.


VERSION 37 SLEEP NOTE PLACEMENT
- Moved the Waketime note to sit under the Bedtime/Waketime inputs and above Quality.
- New line reads:
  "Log both times at Waketime."
- Shortened the Sleeptime footnote to:
  "Total sleep time includes 15 minutes to fall asleep."
- No sleep calculation or logging behavior changed.


VERSION 38 DESCENDING SLEEP TIMES
- Bedtime and Waketime dropdowns now run in descending 15-minute order.
- The list starts at 11:45 PM, then 11:30 PM, 11:15 PM, 11:00 PM, and continues downward through the full day.
- The final entries are 12:15 AM and 12:00 AM.
- Waketime still defaults to the device's current local time rounded to the nearest 15 minutes when no saved Waketime exists.
- Existing saved sleep entries still load normally.


VERSION 39 SLEEP QUALITY ORDER
- Reordered Sleep Quality options to:
  Great
  Good
  Fair
  Poor
- No sleep calculation or logging behavior changed.


VERSION 40 EXERCISE ORDER
- Abs is now always last in the daily Exercise sequence.
- Daily order:
  Monday: Chest -> Biceps & Forearms -> Abs
  Tuesday: Legs -> Abs
  Wednesday: Back -> Lower Back -> Triceps -> Abs
  Thursday: Legs -> Abs
  Friday: Shoulders -> Traps -> Abs
- Reordered individual workout sections from larger/compound muscle groups to smaller/accessory groups where applicable.
- Back now shows Back before Lower Back.
- Biceps & Forearms now shows Biceps before Forearms.
- Shoulders now shows Presses before Lifts and Flys.
- Legs now starts with compound leg presses, then glutes, leg isolation, and calves.
- No saved data, completion tracking, sleep, cardio, or progress behavior changed.


VERSION 41 ONE-SCREEN DAILY INPUT
- Moved the full daily Exercise inputs onto the Home screen.
- Users no longer need to tap into a separate Exercise page for normal daily logging.
- Daily Home flow is now:
  Sleep -> Body Weight -> Cardio -> Exercise.
- Exercise inputs follow the established large-to-small muscle sequence, with Abs always last.
- Example Wednesday:
  Back -> Lower Back -> Triceps -> Abs.
- Added a Save Exercise button directly on Home.
- Kept the existing 0/5 daily completion tracker and saved-history behavior.
- The separate individual workout screens remain available under All individual workouts.


VERSION 42 BICEPS EXERCISE
- Added "Life Fitness Biceps Curl (Plate)" to Monday's Chest + Biceps workout.
- Placed directly under "Curl Reverse (Bar)".
- No other behavior changed.


VERSION 43 MONDAY ABS REMOVAL
- Removed Abs from Monday's Exercise section.
- Monday Exercise now contains only:
  Chest
  Biceps
  Forearms
- Monday daily completion now uses 4 items:
  Sleep, Body Weight, Cardio, Exercise.
- Other weekdays continue to include Abs and remain 5-item days.
- No other workout order, saved history, sleep, cardio, or progress behavior changed.


VERSION 44 SECTION-LEVEL EXERCISE SAVING
- Removed the single Save Exercise button from the main daily page.
- Added one Save button under each Exercise section/muscle group.
- Examples:
  Wednesday: Save Back, Save Lower Back, Save Triceps, Save Abs.
  Monday: Save Chest, Save Biceps, Save Forearms.
- After saving a section, its button changes to "✓ Saved" and displays "Saved today".
- If a saved section's weight is changed afterward, the section shows "Changes not saved" until saved again.
- Partial workouts are now tracked correctly: saving one section does not mark the entire strength workout complete.
- The daily completion counter keeps the same overall structure:
  Sleep, Body Weight, Cardio, Abs when scheduled, and the main strength block.
  The main strength block counts complete only after all of its sections are saved.
- Older workout history remains compatible and is treated as a full-workout save.
- Progress now finds the latest saved value per exercise so unfinished workout days do not hide prior exercise history.
- Full-workout saves from the individual workout screens remain supported.

VERSION 45 NEW GYM MONDAY PLAN
- Replaced Monday's Chest (9), Biceps (8), and Forearms (4) exercises with the supplied list, in the supplied order. New weights start blank.
- Preserved separate section saves and Monday's no-Abs schedule.
- Bell Curl and Bell Reverse Curl have separate history keys for Biceps and Forearms, so their values cannot overwrite each other.
- Historical Monday exercises remain in Progress, labeled Previous gym, and existing saved data and storage key are retained.
- No changes to the other workout plans.

VERSION 46 NEW GYM WEDNESDAY PLAN
- Replaced Wednesday's Back (6), Low Back (2), and Triceps (6) exercises with the supplied names and sequence. New weights start blank.
- Abs remains unchanged and last. Separate section saves and completion tracking remain intact.
- Previous Wednesday exercise history remains visible in Progress, labeled Previous gym. Full-workout resaves retain retired exercise values, as for Monday.
- Existing storage key and all other workout plans retained.

VERSION 47 NEW GYM FRIDAY PLAN
- Replaced Friday Shoulders (6) and Traps (4) with the supplied names and order.
- Consolidated Shoulder subsections into one Save Shoulders section; Save Traps and Save Abs remain independent.
- New movements start blank. Manually entered values for unchanged shoulder movement names carry over, and retired exercise history remains visible in Progress.
- Historical full Shoulder saves remain complete; partial old Shoulder saves do not count as full.
- Preserved all other workout plans and the existing local storage key.
- Included the previously omitted 512px icon referenced by the service worker and manifest, using the existing icon design.

VERSION 48 NEW GYM TUESDAY AND THURSDAY PLAN
- Replaced the shared Legs workout with seven supplied Legs exercises and two Calf exercises, in the supplied order.
- Retained the existing Legs prescription heading; separate Save Legs and Save Calf buttons, followed by unchanged Abs.
- New exercise weights start blank. Previous gym leg history remains visible in Progress and survives same-day full-workout resaves.
- Legacy completed leg and calf sections remain compatible; incomplete legacy leg sections do not count as a full Legs save.
- Other workout plans, local storage key, and daily completion counter unchanged.

VERSION 49 CALF HEADING
- Display Calf 1 x (3 x 12) in the standard green heading on daily and individual workout screens.
- Internal section key remains CALF; existing weights, saved sections, and history are unchanged.


VERSION 50 CALF HEADER CAPITALIZATION
- Display CALF 1 x (3 x 12) on daily and individual workout screens.
- Save Calf button and internal section key remain unchanged.

VERSION 51 DAY-SPECIFIC ABS AND HEADER FIXES
- Abs is scheduled only on Tuesday, Thursday and Friday; weekend makeup uses the selected weekday routine.
- Tuesday: Cable Crunch, Decline Situp. Thursday: Hanging Leg Raise, Decline Leg Raise. Friday: Cable Oblique, Leg Raise Oblique. Abs stays last with its own Save Abs button.
- New routine IDs keep each day independent; new weight inputs start blank. The old Abs routine is archived in Progress and Data, retaining all old records and storage keys.
- Monday and Wednesday completion totals are 4; Tuesday, Thursday and Friday totals are 5.
- Wednesday Save Low Back label; Friday green TRAPS 2 x (3 x 12) header. Existing internal keys retained.

VERSION 52 WEEKEND MAKE-UP LABELS
- Saturday and Sunday selectors show full weekday names and all scheduled muscle groups.
- Workout selection, saving, exercise plans, tips and history are unchanged.

VERSION 53 COMPACT WEEKEND LABELS
- Saturday and Sunday makeup buttons use Mon, Tue, Wed, Thu, Fri; full muscle group labels unchanged.
- No changes to workout plans, saving, or history.

VERSION 54 NAVY EXERCISE HEADERS
- All green muscle-group exercise headers now use the same navy blue as the main app header on daily and individual workout screens.
- All Save buttons remain green. Other section styles, workout plans, saving and history are unchanged.

VERSION 55 CALVES DISPLAY LABELS
- Tuesday and Thursday exercise heading now says CALVES 1 x (3 x 12), with Save Calves.
- Saturday and Sunday make-up selectors use Tue: Legs + Calves + Abs and Thu: Legs + Calves + Abs.
- The internal CALF key, prior saved data, exercise names and layout remain unchanged.
