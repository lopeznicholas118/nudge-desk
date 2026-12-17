# Developer Log – Nudge Desk

## December 17th, 2026

### **Updated** demo video thumbnail

## December 16th, 2026

### **Added** the demo video

## November 23rd, 2026

### **Incorporated** a MIT License

## November 22nd, 2026

### **Updated** README.md file and landing page layout

## November 21st, 2026

### **Added** demo seed data to test fictional contacts

## November 20th, 2026

### **Deployed** nudge desk onto Vercel

## November 19th, 2026

### **Integrated** CI with pull request checks

### **Added** sentry error reporting and /runs page

## November 18th, 2026

### **Added** recorded baseline and edit-ratio usage metric

### **Fixed** month shorthands rejection error with a test

### **Tested** eval judge with calibration

## November 17th, 2026

### **Implemented** CLI to display eval judge results

## November 16th, 2026

### **Created** runner, reports, and comparison

## November 11th, 2026

### **Implemented** Anthropic Claude AI eval judge to assert nudge agent responses are professional yet consistent

### **Included** calibration set for eval judge to verify which nudge agent outputs are acceptable

## November 10th, 2026

### **Incorporated** eval design and tests

## November 9th, 2026

### **Installed** dependencies for the evaluation stage

## November 6th, 2026

### **Tested** nudge UI with agent integration

## November 5th, 2026

### **Integrated** review states and actions in UI

## November 2nd, 2026

### **Integrated** server actions with one shared `requireUser`

### **Added** review actions

## November 1st, 2026

## **Included** draft review states, original_body tracking, and mark_draft_sent

## **Tested** RLS privilege with mutation checks

## **Added** draft body validation and EN/ES translation planning

## **Treated** approved drafts as open

## October 29th, 2026

### **Added** integration tests against local Supabase

### **Integrated** isolation tests with a mutation

### **Implemented** agent with nudge creation

## October 28th, 2026

### **Incorporated** the environment cron secret code with the agent off to test cron runs

### **Implemented** the route and vercel schedule at 13:00 UTC

### **Troubleshot** `DbClient` error with version alignment and TS server reboot

## October 25th, 2026

### **Added** the cron modules

### **Generated** the client's nudges for one week

## October 24th, 2026

### **Incorporated** ISO week math and nudge planning, including week boundaries

### **Tested** nudge plan and when contacts are overdue with a 49/49 pass rate

### **Made** service-role code paths user-scoped

### **Configured** one client type everywhere

### **Extracted** the database half of calendar sync

### **Troubleshot** `DbClient` error with same versions of `@supabase/supabase-js`

## October 22nd, 2026

### **Integrated** supabase migration for nudges with UTC ISO weeks

### **Tested** RLS and constraint tests with 39/39 pass rate

### **Mutated** the nudges database by allowing an INSERT to test RLS system

### **Troubleshot** unspecified message type in SQL leading to mutated tests passing

### **Applied** message type fix to `google_connections.test.sql`

## October 20th, 2026

### **Displayed** the agent to the web server

### **Ran** agent from dashboard and persisted traces

## October 19th, 2026

### **Added** Anthropic API integration

### **Troubleshot** missing `@types/node` leading to a not found "performance" in `agent.ts`

### **Tested** tool and agent outputs with 31/31 pass rate

### **Mutated** `tools.ts` to ensure the security system catches failures

## October 17th, 2026

### **Included** the agent database as a Supabase migration

### **Conducted** RLS testing with a mutation check to verify a working RLS system

## October 13th, 2026

### **Integrated** Google calendar connections

### **Extracted** Google calendar interactions with tests

### **Created** a dashboard with contacts and synced connections to the user's Google calendar

## October 12th, 2026

### **Incorporated** a session proxy

### **Included** Supabase integration storing the user's credentials (email/password auth) in a database

### **Created** website with simple login and dashboard

## October 10th, 2026

### **Added** Zod schemas for contacts and interactions

### **Developed** nudge scoring and ranking according to the preferences of the user

### **Tested** nudge ranking under the command `pnpm --filter @nudge/core test`
– When security is upheld, all 25 tests are passed
– When security is broken (changing `daysSince / cadenceDays` to `cadenceDays / daysSince` at line 47 of the `nudge.ts` file), multiple tests fail

## October 9th, 2026

### **Deployed** the project and configured the start page

### **Created** the GitHub repository with a pull request

### **Integrated** branch protection to block force pushes

### **Built** the database using supabase

### **Tested** the database under the command `supabase test db`
– When security is upheld, 10/10 PASS rate
– When security is broken (configuring `using = (true)` under `contacts_own` in the migration SQL file), multiple tests fail

## October 8th, 2026

### **Created** the github repository for nudge-desk

### **Downloaded** dependencies

### **Scaffolded** pnpm monorepo

### **Debugged** zsh detecting a filename wildcard which resulted in pnpm not receiving the command

### **Troubleshot** the "application path is not writable" error with Claude by creating the apps/ folder

### **Commited** the project to a local Github repository, which will be public tomorrow