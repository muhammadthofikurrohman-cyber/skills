# Solve a Taostats daily puzzle

## Read the clue word for word first

- Open the clue on the Taostats advent page and copy its exact wording into your working notes before you fetch any data.

- Record every step the clue asks for, including counts, thresholds, signer numbers, constants, rounding and units.

- Ask the user to paste the exact clue text when the page will not load for you and you cannot read every step yourself.

- Never paraphrase the clue from memory of the data you already found.

## Fetch and verify the data twice

- Get each input from the Taostats API through the connector below and spot-check it against an independent public source such as the archive chain explorer.

- Log the endpoint, fetch time and result for each API call so a later check can repeat it.

- Stop and investigate when the API and the independent source disagree, and do not name an answer until they agree.

- Use the API for chain data only. Read the clue and submit only on the Taostats web pages.

## Complete the full formula before you name an answer

- Run every step of the clue formula to the end, including any final scaling, division, subtraction and rounding the clue states.

- Never report an intermediate count, total or subtotal as the answer.

- Show the complete calculation with every input and every step in your report before the user submits anything.

- Say the answer is not ready when any step of the formula is still missing, and ask for the exact clue text instead of guessing the missing step.

- Treat the user as the final checker. A report with no complete formula means do not submit.

## Submit without burning guesses

- Submit through the official advent page only and record the returned word only after the site confirms the answer is correct.

- Stop at once when Cloudflare or another block prevents the submit and report the verified answer with its full formula for the user to submit from their phone.

- Treat the in-app device browser as available only when it is readable and active in the current message turn, with the app in the foreground and the screen on.

- Treat a successful page load in an earlier turn as a page load only. Never call the device browser submit route proven until a real submit through it returns the site confirmation.

- Stop spawning browser attempts when the device browser is not readable in the current turn. Report the verified answer with its full formula for a manual submit once, and retest the device route only at an agreed standby time.

- Never retry a blocked submit in a way that burns a guess, and never resubmit a day the site already marked solved.

- Never ask for, accept or send a seed phrase or private key in chat, and never enter puzzle words anywhere except a process the official page itself confirms.

## Available connectors

- [Taostats](~/workspace/custom-connectors/custom.taostats/CONNECTOR.md) for read-only Bittensor chain data through the registered API.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Taostats Advent](https://taostats.io/advent) for the daily clue and the answer submit. When a browser route is available in the current turn, carry the day and the computed answer into `browser.browse` and verify the clue wording and the site confirmation there.

## Alternatives for better results

- Complete the formula from a pasted clue even when page access is blocked, and mark any input you could not verify twice as unverified in the report.

- Recheck the arithmetic from the logged inputs when the user questions an answer, and correct the report before any submit.
