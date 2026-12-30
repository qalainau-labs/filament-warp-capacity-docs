# Changelog

All notable changes to `qalainau/filament-warp-capacity` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.8.3] - 2026-12-29

Run `php artisan filament:assets` after this update.

### Fixed

- **Undo** and **Redo** in the plan could overwrite or delete a booking, or move a phase, that someone else had changed since. It is now left as it is, with a message.
- Importing past hours from a CSV no longer removes the work types and daily notes already in a draft week. A note in the file replaces only the project's note on the row without a work type.

## [1.8.2] - 2026-12-28

### Fixed

- One booking that runs for many years made the projects page, the reports and shared project pages very slow, or kept them from opening. They now open at once, with the same totals.
- With a panel time zone east of UTC, such as Asia/Tokyo, a booking that repeats every two or more weeks could be counted in the wrong weeks. It now follows the week the booking starts in.

## [1.8.1] - 2026-12-27

Run `php artisan filament:assets` after this update.

### Fixed

- Pressing “Later” or “Earlier” several times in a row now moves once for every press. Before, presses made while the grid was still moving were partly lost.
- On slower devices, switching between days, weeks and months could show a much later period instead of today. It now opens on today.
- Changing the scenario or the number of months again while the screen was still loading could put an earlier choice back, so you could end up editing a different scenario. The last choice now stays.

## [1.8.0] - 2026-12-27

Run `php artisan migrate` after this update. The calendar links that people already use keep working, before and after the migration.

### Security

- The secret part of a calendar link (`calendarFeeds()`) is no longer stored as plain text. The table `warp_capacity_profiles` keeps a hash to find the address and a value encrypted with your `APP_KEY` to show it again, so a copy of the database alone does not open anyone's calendar. The new migration `update_warp_capacity_profiles_hide_calendar_tokens` converts the saved addresses. Until you run it, everything works as before and new addresses are still stored as plain text.

### Changed

- `$profile->calendar_token` still returns the token, but a query on that column no longer finds a person; look for `calendar_token_hash`. The token is no longer part of `$profile->toArray()`.
- If you replace `APP_KEY` without keeping the old one in `APP_PREVIOUS_KEYS`, the next time a person opens the address they get a new one, and the old one stops working.
- To go back to an earlier version, roll this migration back first (`php artisan migrate:rollback`); it restores the addresses.

## [1.7.1] - 2026-12-26

### Security

- A signed-in user who could open a CSV import could get the address of another file on the same storage disk. The field now takes only a file you upload.
- Calendars read from a web address are now fetched uncompressed, and a compressed answer is refused, so the size limit holds.

## [1.7.0] - 2026-12-25

### Changed

- **Exchange rates**, **Phases**, **Expenses** and **Work types** write only the rows you added, changed or removed, and the project **Settings**, a person’s profile (with rate changes) and **Close timesheets** write only what you changed. The same goes for editing a **project template**: only what you changed, added or removed in it is written. What a colleague added or changed while the window was open stays. If you both changed the same thing, nothing is saved, a message says so and your typing stays in the window.
- A notification that cannot be sent (plan changes, week ahead, timesheet reminders, alerts, rejected timesheets, approved or declined requests) no longer stops the others or raises an error; it is reported to your error log. A plan change that could not be sent is sent on the next run, and so is an alert that reached nobody.
- The booking events (`BookingCreated`, `BookingUpdated`, `BookingDeleted`, `BookingRequested`, `BookingApproved`) are now dispatched after the database transaction commits, so a booking that is rolled back is not announced. Listeners receive a copy of the booking as it was saved. `BookingDeclined` is unchanged.

### Fixed

- Editing a booking: only what you changed is written, so a colleague’s change to something else stays. Before, the save was refused and the window closed with your typing. If you both changed the same thing (the person, dates, amount and repeat count as one), nothing is saved, a message says so and the window stays open.
- Installing on a database connection with a table prefix (and `prefix_indexes`) failed on MySQL because one index name was too long. Only new installations change.

## [1.6.0] - 2026-12-25

### Changed

- Importing bookings or past hours from CSV: a row whose person or project name belongs to more than one is now skipped and reported (“Use the ID instead”). Before, it was booked on the first one found. To import such rows, write the ID in the `person` or `project` column.
- Undoing a split is refused when the second part has a note that differs from the first part’s. Before, that note was deleted without a word. To join the parts by hand, copy the note to the first booking, delete the second and extend the first.

## [1.5.1] - 2026-12-21

### Fixed

- On PHP 8.5, people without a holiday calendar no longer raise the deprecation “Using null as an array offset” when their holidays and working days are counted.

## [1.5.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Changed

- README: a new section, *Warp Capacity or Warp Scheduler?*, explains which plugin fits which job and links to Warp Scheduler.

### Fixed

- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.4.0] - 2026-12-05

### Added

- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- Opt-in holiday calendars per country or office, with person assignments, public iCal sources and tenant-scoped holiday management.
- Opt-in overbooking and budget threshold alerts, grouped per recipient and tenant, with deduplication, recovery and a dry-run command.
- Plan vs actual on Utilization compares confirmed bookings with logged hours through yesterday, by person and week or month and by project, with variance totals and off-plan people.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Smooth scrolling stops when the device asks for reduced motion, and focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

### Fixed

- A whole day off followed by a half day off for the same person on the same date counted as a half day, leaving working time and bookings on a day off.

## [1.3.0] - 2026-12-03

### Added

- When Warp Audit is installed, booking allocations (bulk create, assigning a placeholder, shifting a project) is recorded as one named operation (`warp-capacity.book`) instead of many separate changes.
- When Warp Audit is installed, applying a template is recorded as one named operation (`warp-capacity.apply-template`) instead of many separate changes.

## [1.2.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages and the shared plan page's print button, which uses `addEventListener` instead of an inline `onclick`; the field that shows a new share link's address selects its text with Alpine instead of an inline `onfocus`. Without a nonce everything works as before.

### Fixed

- In the planner's week view, the heading of a week cut short at the edge of the visible range was clipped in languages with longer dates (German “KW26 28. Juni”, Japanese “W26 6月28日”, Korean, Brazilian Portuguese). The planner now measures the heading and, when it does not fit, leaves the column blank with the full text on hover, as it already did for columns under 40 px.

## [1.1.5] - 2026-11-28

### Fixed

- In the planner's week and month views, a week or month cut short at the edge of the visible range (one day wide, for example) no longer shows a label cut in the middle of a letter. A column too narrow for its label is left blank and shows the full label on hover.
- On screens 1024px wide and up, a long page heading (German “Planung”, French “Planning”) or a page with many header buttons no longer slides under the buttons and gets cut off. The heading keeps its full width and the buttons wrap onto a second row, still aligned to the right.

## [1.1.4] - 2026-11-28

### Fixed

- **When the server's reply to a change went missing, the planner put the bars back without a word** (since 1.1.3). Moving, copying or deleting bookings and undo/redo could look as if nothing happened, although the server may have saved the change. The planner now says "We could not confirm that your change was saved. The plan has been reloaded, so check it before trying again." and shows what the server actually has (new text key `planner.save_unknown`, 10 languages).

## [1.1.3] - 2026-11-28

### Fixed

- **Under heavy load, opening or refreshing the planner could stop with an error** (`Cannot read properties of undefined (reading 'from')`) and leave it loading. When the server's reply goes missing, the planner now asks once more and otherwise keeps the grid it already shows. Moves, copies, deletes and undo/redo are never sent twice: when their reply is missing, the bars go back and the planner reloads instead of showing a success.

## [1.1.2] - 2026-11-26

### Fixed

- **"Work types for every project" started with "What people do on this project"**: the window for work types shared by all projects reused the per-project help. It now starts with its own sentence (new text key `work_types.help_all_intro`, 10 languages).

## [1.1.1] - 2026-11-24

### Fixed

- **Repeat fields in the booking form**: in the planner’s *Book someone* and *Add placeholder* windows, the *Only on* weekdays were squeezed into seven narrow columns, so each name broke into one letter per line (*M / o / n*), and the *Repeat* choice beside them was cut off (*Every w…*). The weekdays now sit in two rows of four across the window, with *Repeat* below them, and both read in full in every language, on phones too.
- **Work types description in Japanese and Chinese**: the description of the *Work types for every project* window had a half-width space between its two sentences in Japanese and Chinese (*…など）。 入れておくと…*). The sentences now join without it.

## [1.1.0] - 2026-11-22

### Added

- Replace or remove the standard pages: `plannerPage()`, `requestsPage()`, `demandPage()`, `baselinesPage()`, `projectsPage()`, `utilizationPage()`, `workReportPage()`, `timesheetPage()`, `approvalsPage()` and `peoplePage()` (each with a `getXxxPage()`). Pass `false` to remove a page or a subclass to replace it; the URL and route name stay the same.

### Fixed
- **Chinese approval message**: the approved-on line of a timesheet had a half-width space between the date and the words in Simplified and Traditional Chinese (*2026年11月22日下午3点10分 已批准。*). It now reads *已于2026年11月22日下午3点10分批准。* (zh_CN) and *已於…核准。* (zh_TW).

- Time off and templates created, changed or deleted from the planner and project pages now also ask your policy (`create`, `update`, `delete`), like their resources do; the buttons are hidden and the calls refused for someone your policy does not allow.

- **Placeholder candidates look from today in the panel's time zone**: when a placeholder had no bookings yet, the "free time" of each candidate was counted from the app's UTC date, so with the panel set to e.g. America/New_York, the panel's today fell outside the counted period during the UTC night. It now starts from the panel's today. The pages' own "today" (Planner, Projects, People, Utilization) is now a plain date at midnight of the app's time zone, like the date columns, so comparing it with a booking's dates no longer shifts by the offset (e.g. 5 hours for New York).
- **Page access rules on a replaced page**: when the app replaced a standard page or resource with a subclass (`xxxPage()`/`xxxResource()`), `canAccessUsing()` and `canWriteUsing()` received the subclass as `$page`, so a rule such as `$page !== Projects::class` did not match and a page the app had closed still opened (HTTP 200). `$page` is now always the plugin's own standard class, whatever the app swaps in. A rule that compared `$page` with the app's own subclass must compare with the standard class instead.

## [1.0.1] - 2026-11-20

### Fixed

- **Console error `warpCapacityPlanner is not defined`**: on pages where Livewire re-renders the Capacity planner inside another Alpine component, the browser console could show `warpCapacityPlanner is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.0.0] - 2026-11-19

### Added

- `demand(false)` and `baselines(false)` on the plugin leave out the *Demand and supply* and *Baselines* pages (and their routes) for teams that don't need them. The dashboard widget then no longer links to *Demand and supply*.
- `navigationGroup()` and `settingsNavigationGroup()` take a closure too, run when the menu is drawn, so the headings can follow each user's language (`fn () => __('Resourcing')`).
- `canAccess()` on the plugin: who may open Warp Capacity at all. Everyone else sees none of its pages in the menu (useful when only some teams of a panel use it).
- Planner: people (or projects) down the side and days, weeks or months across, with a strip per person showing how full each column is. Drag bookings to move them in time or to another person, drag their ends, hold Alt to copy, drag across an empty row to book, undo and redo. Only the rows on screen are drawn; months load as you scroll.
- Units: percent of each person’s time, hours, FTE and person-months; book in % of their time, hours a day, hours a week or FTE.
- Working weeks per person, employment dates, holidays for everyone and personal time off (whole or half days), also from another source with `timeOffUsing()`.
- Placeholders for roles not filled yet, and *Find someone*, ranked by role, skills and free time.
- Tentative projects with a chance of winning: count fully, weigh by chance or leave out.
- Scenarios kept apart from the live plan, compared on *Demand and supply* and applied when ready, with changes made meanwhile in the live plan reported.
- Demand and supply by role, week or month: booked work, placeholders and tentative work against working time, with the periods a role is short in.
- Weekly timesheets: fill in from the plan, submit, take back, approve or send back with a reason, approve several at once. Actuals from another source with `actualsUsing()`.
- Projects: budgets in hours and money, spent so far, forecast at the end, revenue, cost and margin from bill and cost rates per role or person; project settings.
- `ProjectCapacity` schema component for a project’s page, and the `CapacityOverview` dashboard widget.
- Excel and CSV download of the plan.
- Saves refused (and the plan reloaded) when someone else changed the same booking or timesheet meanwhile.
- Permissions (`canPlan`, `canManage`, `canApproveTimesheets`), Filament tenancy, dark mode, phone width, keyboard access to bookings.
- Multi-tenancy: people and projects are limited to the current team through the panel’s ownership relationship (or `tenantRelationship:` on `people()` and `projects()`); people, projects, placeholders and bookings of another team sent from the browser are refused; each panel keeps its own plugin options; a panel without tenancy only shows rows saved without a tenant. The tenant is stored as `tenant_type` and `tenant_id`, so panels with different tenant models (`Team` and `Company`) never mix rows with the same ID.
- Rate changes: from a date, a role or a person gets new bill and cost rates. Hours before the date keep the earlier rate, bookings across the date are split, and the lists show today’s rate with the next change.
- Notifications (`->notifications()`): *your plan has changed* (one message per person once the changes settle), *your week* on Mondays, timesheet reminders and *sent back* with the reason; by mail or in the panel’s bell; with the commands `warp-capacity:send-plan-changes`, `warp-capacity:send-week-ahead` and `warp-capacity:remind-timesheets`.
- Booking requests (`->bookingRequests()`, `canApproveBookings()`): people who cannot approve make requests, shown as dashed bars; *Requests* approves them, books someone else or declines with a reason, and tells the person who asked.
- `Bookings`: book, change, delete, approve and decline from your own code, `Bookings::sync()` to keep one booking per record of yours (Warp Scheduler tasks, orders), `Bookings::forTenant()` outside the panel; and the events `BookingCreated`, `BookingUpdated`, `BookingDeleted`, `BookingRequested`, `BookingApproved` and `BookingDeclined`.
- Billable utilization: the *Utilization* page (planned and from timesheets, by person and month or week) against a target per person, role or `utilizationTarget()`, and the `BillableUtilizationOverview` widget.
- Baselines: keep a copy of the plan and compare it with the plan now (bookings added, changed and removed; hours by project and person).
- Hiring forecast on *Demand and supply*: roles short for four weeks in a row, how many people to hire and when to start (`hiringLeadTime()`).
- Phases with their own budgets and milestones on projects, shown on the project rows of the planner; bookings can say which phase they are for.
- Repeating bookings: only on some weekdays, every 1 to 4 weeks.
- Calendar feeds (`->calendarFeeds()`): each person’s bookings and time off as a private iCal link; `IcsTimeOff` reads time off from people’s own calendars.
- Suggestions for overbooked people: give a booking to a free colleague, move it later or cut it, in one click.
- Timesheets: closing up to a date, a timer that fills the timesheet, importing past hours.
- Billing: approved hours as invoice lines (Excel, CSV and `Billing::lines()`), marking them as invoiced; monthly fees with an hour range (settlement above and below the range); projects billed in another currency with exchange rates.
- Monthly work reports per project, to print or save as PDF (and `WorkReport::for()` for Warp Print templates).
- Importing bookings and past hours from CSV files.
- English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, simplified and traditional Chinese.
- The project templates also ask your app's policy (`viewAny`) when you have one for the model, together with `canManageTemplates()`. So do the roles and time off settings, together with `canManage()`.
- `canAccessUsing(fn ($user, string $page) => …)` and `canWriteUsing(…)` on the plugin let your app decide, page by page, who can open each Warp Capacity page and who can only look at it (write buttons hidden, write calls answered with 403). They add to `canAccess`, `canPlan`, `canManage` and the other rules and never widen them. See *Restricting pages per role* in the README.
- Planner: **Split** in the booking form cuts a booking in two on a day. Both parts keep the amount, note, phase and weekdays.
- Planner: **Shift+click** (or Ctrl/⌘+click) selects several bars. Drag one to move them all by the same number of days — and to another person when they are all on one row — or press **Delete** to delete them. If one of them cannot be changed, none is.
- Planner: in the Projects view, the two-arrows button on a project row shifts the whole project earlier or later by days or weeks, optionally only what starts on or after a day, with its phases and milestones (for people who manage the settings, in the live plan). Bookings that cannot be moved are skipped and counted in the message.
- Planner: **Ctrl+Z** / **Ctrl+Shift+Z** also undo and redo a split, a move or delete of selected bars and a project shift.
- `Bookings::split($booking, $on)` and `Bookings::shiftProject($project, days: 7)` do the same from code.
- **Project templates**: keep the phases, milestones, roles to book and budget of a typical project, counted in days from its start, and plan a new project by choosing a start date (*Projects* → ⋮ → **Plan with a template**). **Save as a template** makes one from a project you already planned; **Remove what a template added** takes one application away again and puts the budget back. Templates are managed under *Project templates* by people who may manage the settings.
- `Templates::create()`, `fromProject()`, `preview()`, `apply()`, `undo()` and `applications()` do the same from code.
- Planner: **Skills and tags** in the toolbar shows only the people who have every skill and tag you tick. People get **tags** (*People* → the person), free labels such as *Remote*.
- Planner: **Find who is free** lists the people with time left between two dates — optionally with enough free hours, a role, skills and tags — and shows only them in the planner, with their free hours. `Availability::find()` does the same from code.
- Planner: **Saved views** keep People/Projects, zoom, unit, tentative mode, search, role and the ticked skills and tags under a name; people who manage the settings can share a view with everyone.
- `templates(false)` turns project templates off for a panel and `canManageTemplates(fn)` says who may use them.
- **Read-only links** for clients: *Projects* → ⋮ → **Share a read-only link** makes a signed address with an unguessable key that shows one project’s phases, milestones and who works on it week by week, without signing in, and prints on A4. You choose how long it works and whether it shows names, hours and the budget (money is off by default; rates, cost, revenue and margin are never shown). **Shared links** lists and revokes them; a revoked or expired link answers 404 at once. `ShareLinks::create()`, `revoke()` and `for()` do the same from code; `shareLinks(false)` and `canShare(fn)` turn it off or say who may share.
- Projects: **Expenses** — subcontractors, licences, travel — with a cost and, optionally, an amount charged to the client. They are added to the project’s cost, revenue and margin, and charged expenses are their own lines in the billing export. `Expenses::add()` and `Expenses::for()` do the same from code.
- Projects: **Fixed price** in a project’s settings makes the agreed price its revenue instead of hours × rates; its hours are left out of the billing lines.
- Timesheets: **work types** (*Design*, *Development*, *Meetings*) per project or for every project. People add a row per project and work type on *My timesheet*; the work report lists hours by work type; billing can group **By work type** (`groupBy: 'work_type'`); hours of a non-billable work type are cost but not revenue and are left out of the billing lines. `WorkTypes::create()`, `for()` and `remove()` do the same from code.
