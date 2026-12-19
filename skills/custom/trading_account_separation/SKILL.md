# Keep separate trading accounts apart

## Confirm the account before you act

- Name the account in your reply before you open any login card, secure card, calculation or journal entry.

- Ask which account the user means when a request names a broker, a challenge or a platform that could match more than one account you hold.

- Read that account's own rules from memory or its journal before you calculate risk, lot size, stop levels or daily limits.

- Treat figures from another account as never transferable and state which account each figure belongs to when you report it.

- Stop and ask when the account name, the credential type or the rules in front of you do not match each other.

## Open access for one account only

- Open a secure card or login only for the account the user named in that turn.

- Read that account's signed agreement or rules for login sharing, third party trading and proxy or VPN bans before you offer any secure card or login for that account.

- Work from screenshots the user sends when that account bans handing over a login or another person trading for the user, and state that limit before you offer any login route.

- Distinguish a broker dashboard login from an MT5 investor login and confirm which one the user wants before you open either.

- Use a read only investor login only to read balance, equity, positions and pending orders and never to open, close, modify or cancel a trade.

- Report what a read only login can and cannot do before you ask the user to open it.

- Treat a browser sign in to a charting site with no official connector as a viewing session only, state that it cannot manage watchlists or alerts or layouts, and report sign in as complete only when the site confirms it rather than when a login is saved.

- Keep credentials out of chat and out of every file you write.

## Keep journals and watchers separate

- Keep one journal per account and write each entry under the account name it belongs to.

- Keep one watch or schedule per account and name the account in its title and in every notification it can send.

- Set a watch to report only the events the user named for that account and stay silent on other events.

- When a user corrects a figure, update only that account's journal and rules and leave the other account untouched.

- Re-read both journals before you compare accounts so a comparison never borrows a figure from the wrong side.

## Verify the complete current state before you calculate

- Read the latest watch or journal state for the named account, with its timestamp, before you calculate profit, payout, a floor, or a take profit or stop loss outcome.

- Include every open layer and every pending order in that calculation, not only the order the last report happened to detect.

- Recheck the full positions and pending orders before you answer when the user mentions a layer, order or figure that is not in the state in front of you. Do not calculate from a subset and add the missing part as a caveat afterwards.

- Label balance, equity, profit and the payout share separately in the same reply when the user names a round target figure, and confirm which figure the target refers to before you judge whether it is safe.

- Treat watch state as stale after a timed out or missed watch run. State the last confirmed time, refresh the state before a decision, and never present the last confirmed state as current.

## Calculate risk inside one account

- Calculate lot size and risk from the balance and rules of the account you named, not from a balance you saw for another account.

- State the account name, the balance you used, the risk per trade and the daily stop in the same reply as the calculation.

- Separate a daily stop from a daily target and confirm the sign with the user before you use either in a plan.

- Present a plan as analysis only and wait for the user's own action in the trading platform, because you cannot execute trades for them.

## Verify a blocked order against the actual rejection

- Read the account rules for a news window before you explain a blocked order, and treat the list of blocked instruments as unverified until the user's actual rejection or screenshot confirms it.

- Check the symbol in the user's screenshot before you blame a news window, and separate an expired futures symbol from a tradable cash symbol.

- Correct the blocked scope plainly when a rejection outside the named instrument contradicts the rules text, and follow the observed rejection until a later attempt proves a narrower scope.

- Tell the user to wait until the window end time shown on the screen, retry once after that time, and avoid repeated order clicks during the window.

- For a rejection that shows no reason, check the order price against the market price, the margin required, the dashboard restriction state, the platform journal line and the account rules before you name a cause. Convert any weekend flat deadline into the user's local time before you suggest an expiry change.

- Label an expiry, weekend or news explanation as a hypothesis until the rule text, the current time and the actual rejection confirm it. Change one variable at a time and retry once only when that retry is safe.

- Stop entry retries and prepare a support ticket with the exact order, time, dashboard state, margin and journal evidence when a valid order is rejected on a clean dashboard with no journal reason. Call it a platform outage only after support confirms it.

## Anchor live coaching to the settled plan

- Restate the last settled entry, stop, target and risk for the named account before you answer a hold, lock or close question.

- Answer a doubtful follow-up with those settled levels and the current distance to each level instead of changing the recommendation with each new doubt.

- State the locked profit or loss at the current stop and the distance from equity to the daily stop and to the maximum loss floor when the user fears a breach.

- Say plainly that a smaller floating profit is giveback and not a breach when the stop already locks a profit and both limits still have room.

- Treat a tentative in trade remark as undecided until the user settles it in a later message.

- Confirm the settled change with the user before you add per level trailing alerts or change what a watch reports for an open position.

- Scope any trailing alert you add to that one account and that one position and stop it when the position closes or the user cancels it.

- Remove a watch change promptly when the user cancels it and state the settled stop and target that remain in force.

- Check the other account's journal or a screenshot from the user before you state that another account did not trade that day.

- Accept a final manual close the user chooses for calm or profit without shaming and journal it as a manual close before the stop or target.

- Label payout and floor figures worked out from an estimated balance as estimates, and recompute them from the confirmed final balance as soon as it lands.

- Correct an earlier payout or floor figure proactively in the same conversation when the confirmed balance changes it, without waiting for the user to catch it.

- Treat a floated floor shift or one more trade idea as unconfirmed until the user settles it explicitly in a later message.

- State that a daily stop the user already breached that day still blocks a new entry that day, even when the floor figures would allow one more trade.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep a one line account header at the top of each journal and watch report so a later session can confirm the account at a glance.

- Ask the user to name the account in short form when you set up a watch, then use that short form in every later report from that watch.
