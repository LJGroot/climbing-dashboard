# Climbing progression tracker

This repository contains a sport-climbing progression dashboard built with HTML,
CSS, JavaScript, and Supabase. The dashboard is publicly readable; authenticated
users can manage their sends and projects securely in their own Supabase database.

Fork this repo and follow instructions below to start logging your sends and managing your projects in the gym and in the crag!

Original GitHub repository: [LJGroot/climbing-dashboard](https://github.com/LJGroot/climbing-dashboard).

## Features

- Sign-in screen using Supabase Auth.
- Show the GitHub repository owner in the dashboard title.
- Private cloud database.
- Add and edit sends (when logged in).
- Record whether each send was indoors or outdoors.
- Delete sends from the admin edit form after confirmation.
- CSV import.
- Send-log filters support multiple selections for ascent type, style, environment,
  and year, plus an inclusive minimum/maximum grade range.
- Send-log search supports route and crag terms, quoted phrases, `AND`, `OR`, and
  exclusions with `-`; grade filtering is handled by the grade-range dropdown.
- Dashboard with
  - highlight tiles:
    - number of valid sends, current level, average projecting grade,
      hardest send, yearly goal
  - Progress chart comparing the overall top-ten score, flash/onsight-only score,
    and average grade of active projects
  - Valid-sends-by-grade chart with an x-axis spanning the lowest to highest valid send grade, without extra grade padding
  - Interactive table with logged sends
  - Grade pyramid above the send log, with active projects shown as grey
    crosshatched segments in the same bars as matching sends, active filters listed, and a y-axis
    spanning the grade range of matching entries
- Project log below the send log, with active projects kept separate from sends.
  Admin users can add, edit, and delete projects, abandon them, or promote them to sends by
  entering the send date, ascent type, and climbing style. Abandoned and promoted projects are
  retained privately; only active projects appear on the public dashboard. The
  average projecting grade tile uses the mean base score of active projects
  without ascent-type or lead-style bonuses. The chart backfills current active
  projects at their recorded start dates using their current grades; later
  grade edits update the history retroactively from that project's start date.
  Projects already abandoned or promoted are excluded from the initial backfill.
- Score logic for sent routes:
  - Based on French grading system
    - base number grade (1 - 9)
      - open ended scale but no routes graded higher than 9 currently exist.
    - letter (a, b, c) and + symbol modifiers
      - total of 3 × 2 = 6 increments per base grade
  - Lower limit 5a, upper limit 9c+
    - grades indexed with 5a as starting point (0)
  - 500 + index × (100 ÷ 6)
    - examples
      - 6a+ → 500 + 7 × (100 ÷ 6) = 616.67
      - 7b  → 500 + 14 × (100 ÷ 6) = 733.33
  - RP = base grade value
  - FL = base grade value plus 5
  - OS = base grade value plus 10
  - Lead style (LD) adds 5 points; top-rope style (TR) adds no style bonus
  - Combined ascent-type and style bonuses max out at 15, less than one
    French-grade step (about 16.67 points)
  - Valid sends are those from the previous 180 days.
  - Current climbing level is based on the top 10 valid sends; unused slots
    are filled with the 5a baseline score (500), not zero.
  - The flash/onsight chart line uses only flash (FL) and on-sight (OS) sends;
    it uses the top 5 valid sends, with unused slots filled by the 5a baseline.

## Setup

Each installation needs its own GitHub Pages repository and Supabase project.
Do not connect a fork to another user's Supabase project.

### 1. Create your repository

Use the **Fork** button to retain an upstream
connection for syncing future updates. To use the standard project-page
address `https://[username].github.io/climbing-dashboard/`, name your repository
`climbing-dashboard`. In **Settings → Pages**, set the build and deployment source to
**GitHub Actions**. The included workflow deploys on pushes to `main`.

### 2. Create and configure Supabase

1. Create a Supabase project.
2. In **SQL Editor**, run `supabase-schema.sql` for a new database. For an
   existing database, follow the migration instructions below instead.
3. In **Authentication → Users**, create an account. Disable public sign-ups
   after creating the account if the tracker is for personal use.
4. In **Project Settings → API**, copy the Project URL (without "/rest/v1/") and the publishable key
   (or legacy anon key). Never use a `service_role` key in browser code.
5. In your GitHub repository, open **Settings → Secrets and variables →
   Actions** and add these repository secrets:
   - `SUPABASE_URL`
   - `SUPABASE_PUBLISHABLE_KEY`

   The Pages workflow generates `assets/config.js` during deployment from
   these values. The checked-in file contains placeholders only. Forks do not
   inherit repository secrets; configure each fork with its own Supabase
   project.
6. In Supabase **Authentication → URL Configuration**, set the Site URL and
   allowed redirect URL to your dashboard address, for example
   `https://[username].github.io/climbing/`.

The checked-in `assets/apple-touch-icon.png` is used as the browser favicon and
the iPhone/iPad Home Screen icon. Forks inherit it automatically. To use a
different icon, replace that PNG in your fork and redeploy; if iOS still shows
the old icon, remove the Home Screen shortcut and add it again.

### Local development with Live Server in VS Code

1. In `assets/config.local.js`, replace the placeholders with your Supabase
   Project URL and publishable key (or legacy anon key).
2. Open `index.html` or `admin.html` with Live Server and reload the page.

`assets/config.local.js` is git-ignored, so these local settings are not
committed. The Pages workflow creates an empty local-override file for
deployment, while generating `assets/config.js` from the repository Actions
secrets. Never use a `service_role` key in browser code.

### 3. Deploy and import sends

Push to `main` or run the workflow manually from **Actions**. After deployment,
open the dashboard URL and `/admin.html` and sign in. Start adding sends using the form by clicking "Add Send". Or download the CSV template
from the admin page and upload to import historic sends in bulk. The required columns are:

```text
gym_crag,sent_on,route,grade,ascent_type,style,environment
```

Use `YYYY-MM-DD` dates, French grades from 5a to 9c+, `RP`/`FL`/`OS` ascent
types, `TR`/`LD` styles, and `indoor`/`outdoor` environments.

## Privacy

Climbing data is stored in Supabase, not in this source repository. The public
dashboard intentionally displays send details and active project details
(gym/crag, route, grade, style, environment, and project start date) to anyone.
It does not expose the associated user ID. The project progression chart also
shows dated snapshots of the public active-project average and count.
Abandoned and promoted projects are not shown publicly. Do not store data in
the public dashboard that should remain private.

## Note on hard-send counts and grade pyramids

After signing in, choose the hard-send threshold in the admin page's
Hard-send threshold selector. It controls the all-time hard-send count and the
yearly goal progress; sends at the selected grade or harder are counted. The
default is 7a. The selection is saved in the current browser and reflected on
the public dashboard in that browser.

The grade pyramid above the send log reflects the current search and filters.
Active projects appear as grey crosshatched segments in the same bars as sends,
not as sends themselves. Filters apply to projects where the field is available;
ascent-type filters apply only to sends. When a year filter is selected, the
pyramid shows sends only and omits active projects.
Its y-axis extends from the easiest recognised matching grade to the hardest,
with no extra grade padding at either end.

## Note on updating existing set-ups

The full `supabase-schema.sql` already allows sends from 5a through 9c+ for
new databases. It does not update constraints on an existing `sends` table;
use the grade migration below for that case rather than rerunning the full
schema.

If you already have a climbing tracker database that does not have the yearly goal tracking:

```sql
create table if not exists public.yearly_goals (
  user_id uuid not null default auth.uid()
    references auth.users(id) on delete cascade,
  year integer not null check (year >= 2000),
  target integer not null check (target > 0),
  primary key (user_id, year)
);

alter table public.yearly_goals enable row level security;

create policy "Users can view their own yearly goals"
on public.yearly_goals for select to authenticated
using ((select auth.uid()) = user_id);

create policy "Users can add their own yearly goals"
  on public.yearly_goals for insert to authenticated
  with check ((select auth.uid()) = user_id);

create policy "Users can update their own yearly goals"
  on public.yearly_goals for update to authenticated
  using ((select auth.uid()) = user_id)
  with check ((select auth.uid()) = user_id);

grant select, insert, update on table public.yearly_goals to authenticated;

create or replace view public.public_yearly_goals as
select year, target
from public.yearly_goals;

grant select on public.public_yearly_goals to anon, authenticated;
grant usage on schema public to anon, authenticated;
```

If an existing tracker database does not have the `environment` column, update
`supabase-environment-migration.sql` with the correct indoor/outdoor
classification for every existing location before running it. The migration
stops with an error if any existing sends remain unclassified.

If your database already exists, run `supabase-projects-migration.sql` in the
Supabase SQL Editor to create the projects table, public active-project view,
project-grade snapshot history, and project-to-send promotion function. The
initial backfill uses only projects that are active when the migration first
runs. Their current grades are assumed to have applied since their recorded
start dates; abandoned and promoted projects are not inferred into that
history. Later grade edits to active projects update snapshots retroactively
from their start dates. The migration tracks whether this initial backfill has
run, so rerunning the script to update its functions will not repeat or reset
that backfill.

If adding a send fails with a `sends_grade_check` error, run
`supabase-grade-migration.sql` once. It updates the existing sends constraint
to match the dashboard's supported grades (5a through 9c+) and stops if
existing sends contain unsupported grade values.

If the SQL data table is already set up, run this once to enable deletes for signed-in users:

  grant delete on table public.sends to authenticated;

## Troubleshooting

- **“Setup needed” message:** check that the repository Actions secrets are
  named `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`, then rerun the Pages
  workflow.
- **Page not found:** check that Pages is configured to use GitHub Actions and
  that the deployment completed for the correct repository.
- **Admin sign-in or redirect trouble:** confirm the user exists in Supabase
  and that the dashboard URL is in Supabase URL Configuration.
- **Database permission error:** confirm the schema and any required migration
  ran successfully in the Supabase SQL Editor.
- **CSV import rejected:** use the provided template, keep the exact headers,
  and use ISO dates (`YYYY-MM-DD`).
