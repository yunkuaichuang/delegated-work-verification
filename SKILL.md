---
name: delegated-work-verification
description: Brief, bound and verify delegated agent work: hard boundaries in the brief, patrol while it runs, and independent re-verification before reporting it done.
---

# Brief, bound and verify delegated work before you report it done

## Put the hard boundary in the brief before you delegate

- Write the allowed files, hosts, accounts, data classes and actions in the brief before any delegate starts.

- Write the forbidden surfaces in the brief with the same prominence as the task itself.

- Forbid every delegate from reading or enumerating environment variables, `.env` files, credentials or secret stores in any form, including key names, counts, lengths and boolean checks.

- Forbid indirect access through scripts, imports, test fixtures, database helpers or diagnostic commands that load environment values on the delegate's behalf.

- Stop the delegation and escalate when the task needs a secret, credential, environment value or payment private key, and let the main agent handle it only after the user authorises that exact step.

- Never ask the user or a delegate to paste a password, key or token into chat, and use a user controlled file or secure entry route instead.

- Classify every account, tenant, dataset and scheduled job the work can touch as real, test, demo or system before dispatch.

- State the worst case call count, cost cap, retry limit and stop condition for paid model, API, GPU and messaging work before dispatch.

- Forbid test, demo and retired system work from calling paid services unless the brief names a metered exception and a hard cap.

## Put verifiable checks in the brief

- Find the skill or method the work needs and read it before you write the brief.

- Write the exact skill path and the exact skill name in the brief and drop a skill path you could not open.

- List every reference the user gave and require the delegate to view each one before building.

- Name the design skill or method the work needs when the result is visible to the user and require it before any building starts.

- Name the acceptance check the delegate must run, such as a live browser screenshot or a named test command, and forbid a done report without it.

- Require raw counts, file paths, deployment state and the exact surfaces checked in the delegate report.

- Keep the brief in your working notes so a later round can check the delegate against the same brief and audit whether it crossed the boundary.

## Patrol the whole chain while work runs

- Create the patrol mechanism in the same turn you dispatch long, paid or rented work, before you report the work as dispatched, at the interval named in the brief or ten minutes when the brief names no interval.

- Treat an interval written in a brief, a promise to check, and a monitor that only exists in a report as no patrol at all.

- Name the mechanism you created, its interval and the activity signal it reads in the dispatch report, and say plainly when work is unpatrolled because no mechanism could be created.

- Verify the first patrol tick actually fires and reads a real activity signal such as last activity time, output count or file change time, worker state, or rented resource use and billing state.

- Treat process alive, a summary health level of ok, and an empty pending queue as masking evidence, and read the warning and fault detail behind the summary on every tick.

- Judge stuck from the coordinator and every worker beneath it together, because a coordinator waiting on workers can look idle while the chain is active.

- Kill and re-dispatch, or release the rented resource, when the whole chain is silent past the brief threshold, and use thirty minutes when the brief names no threshold.

- Report a stuck chain, idle rented time and its cost to the user before the user has to ask, because idle rented time is spend with no output.

- Record route, model or card, output count, wall time, unit price, idle time and total cost for paid or rented work while it runs.

- Prove an alert route end to end before you claim alerts are copied to you or queued for you, by seeing a real or test warning with its detail reach the place you actually read.

- Treat a sent alert as a new event that triggers a check, not only an alert still waiting in a pending queue.

- Set a recovery recheck after a fix, recharge or restart and confirm failures stop increasing and fresh output appears, instead of assuming the recovery worked.

- Check the age of the last success against the expected cadence after any restart, because a restart must not reset the due time and starve a job that was already overdue.

- Stop and report before a release, shutdown or deletion reminder when open tasks, unreviewed artifacts or unfinished reruns still exist.

- Escalate only decisions, authorisation needs and blockers to the user, and keep routine progress in working notes.

## Inspect secrets only outside delegation

- Treat keys, tokens, passwords, private keys, session values, cookies and account identifiers as secret before you open a file or run a command.

- Treat a multiline value as fully secret because masking that covers only the first line still exposes every later line.

- Let only the main agent check presence after user authorisation, and report only a boolean result or a length without printing a value, a matching line or an environment block.

- Verify a format by length, prefix or parse success inside a script and report only the test outcome.

- Keep secret values out of command arguments, URLs, log lines, delegated briefs and reports.

- Report an exposure by naming the key, time and place without repeating any part of the value, and recommend rotation through the owning service.

## Re-verify the delegate report before you relay it

- Treat a coordinator or subagent summary as a claim and never relay its status as your own finding.

- Re-run the decisive test yourself or read the code, diff, deployment state and test output the claim rests on before you report it.

- List passed, failed and skipped checks separately and count a skipped check as not passed.

- Check that the reported test counts add up to the tests that actually ran and ask for the raw output when they do not.

- Audit the report against the brief boundary, forbidden surfaces, account classes and cost cap before you accept it.

- Name the check you could not run and keep the work marked unverified until that check runs.

- Own a relayed claim in one sentence and correct it with only the corrected claim when a later check contradicts it.

## Alternatives for better results

- Ask the delegate to return raw test output and file paths with its summary so re-verification is one read.

- Split a large delegation into smaller briefs so each report can be re-verified on its own.

- Use a provider key identifier or fingerprint to prove which key is active without revealing the key.
