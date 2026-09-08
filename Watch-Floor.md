# Watch Floor

One page over the API (`services/ui/index.html`): a map with vessels, zones and watched areas on the left, tabs for Alerts, Investigations, Tasking and Audit on the right.

- The watching selector lists every watched region; choosing one fits the map and filters the vessels. Alerts stay global.
- Alert cards show kind, vessel, window, severity and confidence, the Watch agent's reason and the evidence it used. Track draws the last twenty four hours with silent periods as dashed segments.
- Investigate opens a job; the progress card follows it to the report. Reports carry a headline, timeline, indicators and counter indicators, information gaps, recommended actions, the collection plan, evidence, caveats and provenance.
- Tasking proposals wait for Approve or Reject; the decision is stamped with the officer and the time.
- The audit tab filters the append only log by vessel.
- Keyboard: `j`/`k` select, `i` investigate, `t` track, `Shift+A` accept, `Shift+R` reject, `Esc` clear. Review actions need Shift so stray typing cannot decide anything.
- Everything an agent wrote is marked "AI draft" until an officer reviews it.

On AWS the officer identity comes from the Cognito sign in and is locked in the header; locally it is a typed id. Access details: [docs/ACCESS.md](https://github.com/techwithshadab/argus/blob/main/docs/ACCESS.md). Use cases: [docs/USE_CASES.md](https://github.com/techwithshadab/argus/blob/main/docs/USE_CASES.md).
