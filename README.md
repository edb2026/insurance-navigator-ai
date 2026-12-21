# Insurance Navigator AI

Helps people in the US whose insurance claim was denied or underpaid. A visitor picks their state, pastes the insurer's letter and enters the amounts, and gets:

- a plain-language read of the decision and red flags (signs of an unfair denial or lowball offer)
- key deadlines
- an appeal letter draft (always in English, since it goes to a US insurer)
- a link to their state insurance regulator
- a path to a licensed insurance attorney in their state

**Status:** first prototype. One self-contained page, `index.html`, with no build step. Open it in a browser.

## Scope

- **Insurance types:** home / fire first. Auto and health are planned.
- **States:** all 50 plus DC are listed. Each state is a rules pack in `PACK` inside `index.html`:
  - **CA:** full pack (claim decision deadline, denial-letter rules, time limit to sue, regulator)
  - **TX, FL, NY:** key law and regulator only
  - **Everything else:** national rules plus a link to the NAIC list of state insurance departments

  To add a state, add an entry to `PACK`. You don't need to change any code.
- **Languages:** English (default), Spanish and Russian. To add a language, add it to `LANGS` and add a block to `D` with the same keys as `es`. Any missing key falls back to English.

## Known limits of the prototype

- Letters are checked with keyword rules on the visitor's device. The production version replaces this with an AI model.
- The attorney directory is a placeholder.
- **Every state rule must be reviewed by a licensed attorney before launch.**
- Attorney monetization: flat listing or subscription fees, not per-client referral fees, which most state bar rules restrict. Confirm with counsel.

## Disclaimer

General information only. This is not legal advice and not a law firm.
