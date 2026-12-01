# Planner: Specification

## 1. Problem statement
People with many tasks and events to keep track of often end up with them spread across separate apps, notes and memory, which leads to missed deadlines and forgotten appointments. Day Planner is a web application that brings tasks, events and a calendar together in one place. The first user is me, and I will use it to organise my daily tasks, track appointments and plan which tasks to do on which day. Version 1 covers user accounts, a to-do list, optional times and durations for tasks, and a calendar view. Repeating items and notifications are planned for later versions. It runs in a browser on any device, and each user logs in and only sees their own data.

## 2. Goals and non-goals

### Goals

- Users can create an account, log in and log out
- Each user can only see and change their own data
- Users can create, edit, complete and delete tasks
- Tasks can have an optional due date, an optional time and an optional duration
- Users can view their tasks on a calendar (day, week or month)
- The app is usable on a phone and a laptop browser
- Data is stored in a cloud database so it syncs across devices
- Every feature is covered by automated tests that run on every push

### Non-goals

- Repeating tasks and events
- Events as a separate item type (tasks only in v1)
- Notifications and reminders (in-app, email or push)
- Password reset by email
- Syncing with Google Calendar or other calendars
- Sharing tasks or calendars with other users
- A native mobile app
- Sign in with Google and other non-email login options

## 3. User stories

### Accounts

- US-1: As a new user, I can register with an email and password so that I have my own account
- US-2: As a user, I can log in with my email and password so that I can access my data
- US-3: As a user, I can log out so that nobody else using my device can see my data

### Privacy

- US-4: As a user, I can only see and change my own tasks so that my data stays private

### Tasks

- US-5: As a user, I can create a task with a title so that I can record something I need to do
- US-6a: As a user, I can add an optional description to a task so that I can note details
- US-6b: As a user, I can set an optional due date on a task so that I know when it is due
- US-6c: As a user, I can set an optional time and duration on a task so that I can block out time to do it
- US-7: As a user, I can see a list of my tasks so that I know what is outstanding
- US-8: As a user, I can edit a task so that I can fix or update details
- US-9: As a user, I can mark a task complete so that I can track what is done
- US-10: As a user, I can delete a task so that I can remove things I no longer need
- US-11: As a user, I can filter my tasks by status so that I can focus on what is outstanding
- US-12: As a user, I can see which of my tasks are overdue so that I don't miss deadlines

### Calendar

- US-13: As a user, I can view my tasks on a calendar by day, week or month so that I can see what I need to do and when

### Cross-device

- US-14: As a user, I can log in from my phone or laptop and see the same tasks so that my planner is always up to date

## 4. Acceptance criteria

### US-1: Register

- Given a valid email and password, when I register, then my account is created and I can log in
- Given an email that is already registered, when I register, then I see an error and no second account is created
- Given an invalid email format or an empty password, when I register, then I see an error and no account is created
- My password is never stored in plain text

### US-2: Log in

- Given correct credentials, when I log in, then I am signed in and can see my tasks
- Given a wrong password or an unknown email, when I log in, then I see a generic error and I am not signed in
- Given I am not logged in, when I open a task page, then I am sent to the login page

### US-3: Log out

- Given I am logged in, when I log out, then my session ends
- Given I have logged out, when I open a task page, then I am sent to the login page

### US-4: Privacy

- Given I am logged in, when I list tasks, then I see only my own
- Given another user has a task, when I try to view, edit, complete or delete it, then the request is rejected
- Given I am not logged in, when I call any task endpoint, then the request is rejected

### US-5: Create a task

- Given a title, when I create a task, then it appears in my list
- Given an empty title, when I create a task, then I see an error and nothing is saved

### US-6a: Optional description

- Given only a title, when I create a task, then it saves with no description
- Given a description, when I save a task, then it is stored and shown

### US-6b: Optional due date

- Given a due date, when I save a task, then it is stored and shown
- Given no due date, when I save a task, then it saves without one
- Given an invalid date, when I save a task, then I see an error and nothing is saved

### US-6c: Optional time and duration

- Given a due date, a time and a duration, when I save a task, then all three are stored and shown
- Given a time but no due date, when I save a task, then I see an error (a time needs a date to attach to)
- Given a duration but no time, when I save a task, then I see an error (a duration needs a start time)
- Given a duration that is zero or negative, when I save a task, then I see an error

### US-7: Task list

- Given I have tasks, when I open my list, then I see all of them
- Given I have no tasks, when I open my list, then I see an empty-state message

### US-8: Edit a task

- Given an existing task, when I change its details and save, then the changes appear in my list
- Given an existing task, when I clear the title and save, then I see an error and the old title is kept

### US-9: Complete a task

- Given an open task, when I mark it complete, then it shows as done in my list
- Given a completed task, when I reload the page, then it is still marked done

### US-10: Delete a task

- Given an existing task, when I delete it, then it no longer appears in my list
- Given a deleted task, when I reload the page, then it is still gone

### US-11: Filter by status

- Given a mix of open and done tasks, when I choose "open", then only open tasks are shown
- Given a mix of open and done tasks, when I choose "done", then only done tasks are shown
- Given I choose "all", then every task is shown

### US-12: Overdue tasks

- Given an open task with a due date in the past, when I view my list, then it is marked overdue
- Given a completed task with a due date in the past, when I view my list, then it is not marked overdue
- Given a task with no due date, then it is never marked overdue

### US-13: Calendar view

- Given a task with a due date, when I open the calendar, then it appears on the correct day
- Given a task with a time and duration, when I open the day or week view, then it appears at that time for that length
- Given a task with no due date, when I open the calendar, then it does not appear on the calendar
- Given I switch between day, week and month, then the same tasks are shown at the right level of detail

### US-14: Cross-device

- Given I create a task on my laptop, when I log in on my phone, then I see the same task (manual check)

## 5. Data model

### users

| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| email | text | Required, unique |
| password_hash | text | Required, never the plain password |
| created_at | timestamptz | Required, defaults to now |

### tasks

| Column | Type | Notes |
|---|---|---|
| id | uuid | Primary key |
| user_id | uuid | Required, foreign key to users(id), delete tasks if user is deleted |
| title | text | Required, not empty |
| description | text | Optional |
| due_date | date | Optional |
| start_time | time | Optional, only allowed if due_date is set |
| duration_mins | integer | Optional, must be greater than 0, only allowed if start_time is set |
| status | text | Required, 'open' or 'done', defaults to 'open' |
| completed_at | timestamptz | Optional, set when marked done |
| created_at | timestamptz | Required, defaults to now |
| updated_at | timestamptz | Required, updated on every edit |

### Relationships

- One user has many tasks.
- Every task belongs to exactly one user.

### Indexes (planned)

- users(email) unique, so duplicate emails are rejected and login lookups are fast
- tasks(user_id, due_date), for "my tasks this week" calendar queries

## 6. API outline

All endpoints use JSON. Everything except register and login requires a logged-in session (cookie).

### Auth

| Method | Path | Purpose | Story | Success | Errors |
|---|---|---|---|---|---|
| POST | /auth/register | Create an account | US-1 | 201 | 400 invalid input, 409 email already used |
| POST | /auth/login | Log in, set session cookie | US-2 | 200 | 401 wrong credentials |
| POST | /auth/logout | End the session | US-3 | 204 | |
| GET | /auth/me | Return the current user | US-2 | 200 | 401 not logged in |

### Tasks

| Method | Path | Purpose | Story | Success | Errors |
|---|---|---|---|---|---|
| POST | /tasks | Create a task | US-5, 6a, 6b, 6c | 201 | 400 invalid input, 401 |
| GET | /tasks | List my tasks (optional filters) | US-7, 11, 12 | 200 | 401 |
| GET | /tasks/{id} | Get one task | US-4 | 200 | 401, 404 |
| PUT | /tasks/{id} | Edit a task | US-8 | 200 | 400, 401, 404 |
| POST | /tasks/{id}/complete | Mark a task done | US-9 | 200 | 401, 404 |
| DELETE | /tasks/{id} | Delete a task | US-10 | 204 | 401, 404 |

### Query parameters for GET /tasks

| Parameter | Example | Purpose | Story |
|---|---|---|---|
| status | ?status=open | Filter by open, done or all | US-11 |
| overdue | ?overdue=true | Only overdue tasks | US-12 |
| from, to | ?from=2026-12-01&to=2026-12-07 | Tasks due in a date range (calendar) | US-13 |

### Other

| Method | Path | Purpose |
|---|---|---|
| GET | /health | Checks the API and database are running (used in Phase 2) |

## 7. Open questions

| # | Question | Options | Current leaning | Status |
|---|---|---|---|---|
| 1 | How is the user kept logged in? | httpOnly session cookie, or JWT | Cookie: simpler and safer by default | Open |
| 2 | uuid or integer ids? | uuid (unguessable, larger), integer (smaller, faster, guessable) | uuid | Open |
| 3 | Can a task have a time but no due date? | Reject with an error, or default the date to today | Reject (a time needs a date) | Open |
| 4 | Do tasks without a due date appear on the calendar? | Hide them, or show them in an "unscheduled" panel | Hide in v1 | Open |
| 5 | How are time zones handled? | Store local date and time only (v1), or store UTC plus a timezone name | Local values only for v1; revisit before reminders and recurrence | Open |
| 6 | Should overdue be stored or calculated? | Stored column, or calculated at query time | Calculated, so it never goes stale | Open |
| 7 | Should `status` be text with a check constraint, or a Postgres enum? | Text + check, or enum | Text + check: easier to change later | Open |
| 8 | Where does validation live? | API only, or API and database constraints | Both | Open |
| 9 | Where will it be deployed, and which hosted Postgres? | Render, Fly.io, Azure; Neon, Supabase | Decide in Phase 5 | Open |
| 10 | Should deleting a task be permanent or a soft delete? | Hard delete, or a `deleted_at` flag | Hard delete for v1 | Open |