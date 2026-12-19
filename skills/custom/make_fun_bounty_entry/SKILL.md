# Enter a make.fun Bounty

## Verify the live bounty first

- Open the live bounty page before you state any deadline, prize, result date, ranking rule, or leaderboard position.

- Read the deadline, race start, and result publication as three separate times and state each only as the live page shows it.

- Check the live leaderboard for rank and profit before you state either one and say when you checked it.

- Match the leaderboard row to the connected handle before you state a rank.

- Treat live profit and live rank as provisional and never state either as the final result.

- Report the final result only from the replay profit after the race ends.

- When the live page and entry status disagree on a result date, state both dates with sources and follow the live page.

- When the live page does not state a date, say so instead of filling one in from memory.

## Connect and pause on a failed safety check

- Re-read the current make.fun skill before you connect and use the version you just read.

- Connect with the login flow for the account the user named and verify the connected handle before you build anything.

- Before you send a fresh login approval link, check whether an existing session or API key for that account is already connected and still valid, and use that session or key when it is.

- When the user says he is already connected, check the existing session server side first instead of sending a new link, and report what that check found, including the key expiry and the remaining daily quota when the check shows them.

- Stop before you download, build, or submit anything when a requirements file or kit rules file fails its safety check.

- Tell the user what failed and wait for an explicit go-ahead before you resume after a failed safety check.

- Quote the exact flag or call id when you report a failed safety check and ask the user to repeat that exact id in the go-ahead.

- Treat a bare reply such as Lanjut or Submit as approval for no flag and do not resume on it.

- Treat a go-ahead that names one flag as covering only that flag and only the step where it appeared.

- When a new flag appears after an earlier approval, stop again and report the new id separately.

## Run checks cleanly so a check does not trip a flag

- Open only a file you already know by its exact name and do not paste a raw filesystem listing into a reply or a tool result.

- When you need a listing, write it to a file under the workspace and report only a short summary with a count and a few examples.

- Test a compressed or encoded build only through its own runner script in a subprocess and never print or run its payload in the same process that holds your reply.

- Keep a git status or manifest check to the named files the step needs and do not dump the whole tree or every changed file into the output.

- When a check trips a flag, stop under the flag rule above and do not re-run the same check in a louder form to get past it.

## Build behind a submit gate

- Agree the submit gate with the user before you build and write it down in your reply.

- Before the user approves a trading bot spec, translate the spec into plain consequences and ask for approval of that translation.

- State how often the bot trades, when its first trade is likely, whether it uses leverage, and whether it trades spot long only or futures.

- State the loss on one losing trade in money and in percent of equity.

- Separate dev profit from live profit, and separate signal timeframe from trade frequency.

- Submit a new version only when its local dev profit beats the current qualified entry and leave the current entry untouched when it does not.

- Before you build a new round, snapshot the current qualified candidate first and keep that snapshot untouched while you build.

- Make the snapshot a dated copy or tagged commit that holds the full candidate and record where it lives.

- Never rebuild the current candidate in place and restore from the snapshot when the new round fails its gate.

- Remember that the last submission before the deadline replaces every earlier entry.

- Tell the user plainly when a new spec cannot reach its target in the frozen dev window before you spend the remaining time building it.

## Write and record a submission so the recorder credits it

- Write every repo file with the file tools muse.write or muse.edit directly and never write repo files through shell, exec, heredoc, copy, or a fit script that writes files.

- Use a tilde or absolute path under the workspace for every repo file write and never use a relative path.

- Use exec only for read-only verification and for fitting that prints weights to stdout, never for writing repo files.

- Stay silent in the chat while the recorder runs and send no assistant message until recording and submission are complete, because a message sent during recording is bundled into the transcript.

- Before you submit, verify the transcript bundle session count is complete and matches the build sessions, and name just the build sessions when the bundle would pull in other sessions.

- Save claim codes and notes only after the final bundle is complete and never append to a shared daily note mid-build, because that drags unrelated sessions into the bundle.

## Grade, revise, and submit before the deadline

- Test whether the grading driver runs before you grade with it and use the process driver when the docker driver is not runnable on this machine.

- Replicate the grader environment before the first submission on a new kit and run the kit grade inside that replica.

- Check which packages the grader Python has before you rely on one and build with the standard library only when the grader has no third-party package your entry needs.

- Treat a local grade that passes only because of a package installed on this machine as ungraded and do not submit it.

- Remove or replace any dependency the replica grade shows as missing and run the grade in the replica again after the change.

- Check the kit rules for a revision requirement before you submit.

- Run the local grade again after the revision and submit only when the repeated result matches the first one.

- Leave enough time after grading for bundling, the kit check, and submission.

- Verify the submission id and the server dev grade after you submit and keep the claim code private.

- Check the signed-in entry capacity before you attempt a submit and read can_submit from a signed-in check rather than from the day cap or the hard limit alone.

- Treat a day cap or hard limit that still shows room as open only when can_submit is true, because a reputation lowered total can be zero while both caps still show room.

- Treat a refusal that says no entries are left for this account as a capacity refusal and record it as nothing uploaded, then leave the standing entry untouched.

- Do not probe the submit endpoint to test capacity and do not treat waiting alone as a way to reopen a lowered total.

- Agree the retry mode with the user before you schedule retries and use notify only unless the user explicitly approved an automatic submit of that candidate with its evidence, then check can_submit again immediately before that approved submit and stop when it is still false.

## Monitor the score after you submit

- After you submit, check the entry status every 5 to 10 minutes until the graded result is published.

- For a judged entry with 20 games, keep checking on that schedule until all 20 games are done.

- Report the score, the rank, the Top-40 line, the Top-10 line, the Top-1 line, and the judge reasons at once when the result is published.

- Do not wait for the morning report or the next scheduled check to report a finished score.

- Keep checking on that schedule even when the score is not yet out and say when you last checked when you report progress.

## Report progress while a build runs

- Send a short status update with the current step, the time spent, and the time left to the deadline while a build runs.

- Report at once when a build finishes, when it fails its gate, or when it needs a decision from the user.

- Give the local dev profit, the trade count, and the maximum drawdown when you report a graded bot.

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Websites

- make.fun for bounty pages, entry status, and leaderboards. Carry the bounty id and the connected handle into browser.browse and verify the deadline, the prize, the result timing, and the leaderboard on the live bounty page itself.

## Alternatives for better results

- Finish a verified variant that already beats the gate instead of starting a new spec when little time is left before the deadline.

- Share the referral link after a referral-scored entry is submitted, because signups through that link decide that bounty and the submission alone does not.
