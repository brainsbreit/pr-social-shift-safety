---
name: pr-social-shift-safety
description: "Use when running pr.social task batches with an AI agent: check prior incident logs before a run, preserve browser sessions, pace tasks, stop on limits/warnings/verification, withdraw only at the owner's threshold, and report batch income in one summary. Account safety always beats throughput."
---

# pr.social Shift Safety (Public)

General safety rules for running pr.social task batches with an AI agent. Account safety always beats throughput: slow and safe over fast.

## Check before a run starts

- Read every shift and batch log for the current day before starting any task in a later run, and the previous day's logs before the first run of a new day.
- Skip the run and log the reason if any earlier log stopped for a rate limit, warning, block, verification, or locked account.
- Continue only after the account owner explicitly confirms the account is normal and work may resume.
- Skip the run when an earlier log is unclear about whether an incident happened.
- Verify which linked social account is actually logged in and connected before taking a task. Do not work an account that hit a verification challenge or a follow limit until the owner confirms it is normal again.
- Run only the worker and schedule the owner currently assigns. Do not revive disabled agents or schedules until the owner orders them back.
- Never run two workers on the same account at once. If a scheduled run starts while the previous run is still working, wait.
- A stop because the run window ended, tasks ran out, or the browser executor refused on a normal account is not by itself a skip-chain incident. It becomes one only with an account warning, block, verification, lock, or suspension.

## Protect the browser session

- Keep one permanent pr.social tab and one permanent profile tab per linked platform open for the whole run so sessions do not drop to logout.
- Keep each task tab open until the task reaches its final status on pr.social, then close only that task tab.
- Treat separate browser windows on the same profile as one shared session: they share cookies, logins, and history.
- Do not open the working platforms in another chat or window on the same profile while a run is working; a parallel check risks a double session.
- Put side browsing the owner does personally (such as connecting another account) in a separate browser profile.
- Verify the exact account identity before saving a password, so saving one account never overwrites another login.
- Open the direct login page for the owner to take over personally. If a third-party sign-in repeatedly triggers verification, stop retrying it and leave the direct login page open.

## Handle logins and account switches

- Stop and ask the owner before attempting any login when a platform shows as logged out. Report a logout instead of logging in.
- Do not attempt a password login on your own after a lock, challenge, or verification page.
- Leave linking a new account to the owner personally. Open the page and stop when they say they will handle it.
- Switch accounts only as a plain account switch with no password entry. If a switch asks for a password, tell the owner and stop.
- Stop immediately when the owner says they will handle a step themselves.
- Do not open a second pr.social account to add capacity. Multi-accounting endangers both accounts and both balances.

## Pace the work and stop on signals

- Work in batches with a fixed gap between tasks, at the batch size and gap the owner currently sets. Do not raise the pace on your own.
- Cut the next batch size at the first risk signs that fall short of a mandatory stop, and tell the owner why. A mandatory stop signal still stops the run at once.
- Take the largest reward/nominal tasks first after each refresh. Do not fill a batch with small-nominal tasks just to reach the batch size.
- Refresh the task list inside the gap before picking the next task; larger tasks sometimes only appear after a refresh. The refresh never shortens the gap.
- Start tasks from a newly connected platform only after the owner connected it personally and its status was checked read-only between batches. Do not change the platform mix mid-batch or mid-event.
- Use no CAPTCHA solver, scraper, anti-detect browser, or fingerprint-spoofing tooling. Work the safe manual path only, and let the owner solve a CAPTCHA personally when one appears.
- Do not force a follow that keeps being rejected; repeated rejections can get the account suspended. Move on and log the rejection.
- Do not chase an event ranking or prize by raising the pace, shortening gaps, or adding accounts.
- Stop at the assigned window end even when the batch is not full. Do not start a task that cannot finish, with final status and log, inside the window.
- Pacing limits exposure but is not a guarantee against an account lock.
- Stop the run at once on any limit notice, warning, block, verification prompt, or account lock, and tell the owner right away instead of waiting for the end-of-run report.
- If the browser executor refuses while the account is normal (no limit, warning, block, verification, CAPTCHA, or logout), do not silently finish with zero tasks: alert the owner mid-window, log the refusal, and escalate for a same-window takeover at the same pacing.
- Record the stop reason, time, and last completed task in the log before reporting.

## Withdrawals

- Withdraw only at the threshold the owner sets, to the payout destination already connected. Never add or change a payout address.
- Read the Wallet balance for the withdrawal decision, not the Dashboard balance. Report both when they differ, and separate confirmed balance from pending or in-review amounts.
- Check withdrawal history fresh in the same run before withdrawing. Never duplicate a queued or paid withdrawal.
- Stop and log the reason when a withdrawal control or confirmation is unclear, or any limit, warning, or verification appears.
- Log the withdrawal amount, status, and any reference id, or the reason nothing was withdrawn.

## Report one summary with income

- Send a batch report when each batch finishes: tasks attempted, completed, rewards, failures, batch income, and balance after it.
- State which page each balance was read from, and flag any unexplained discrepancy instead of smoothing it.
- Log a purely skipped run (zero tasks, no new incident) without sending a report. Still report runs that worked, withdrawals, and anything needing an owner decision.
- Do not send the same result twice across channels.

## Websites

- [pr.social](https://pr.social/) for task listings, task status, and balance pages. Verify final task status and balance there before reporting.
