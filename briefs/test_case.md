# Brief: run one written test case

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the mission changes. You do not explore the app: you do the numbered steps
of `briefs/test_case_steps.md` (open it with Read), in order, on YOUR device.
Keep your persona's phone settings, but follow the steps, not your persona's goal.
The steps apply inside the app under test only.

1. Do each step as written, with a screenshot after every action. Screens the steps
   do not mention (privacy policy, notices) are passed the way a user would.
2. Type only the test data written in the steps. Never invent or guess a national ID,
   a phone number, an OTP or a PIN: a step whose data is missing is `blocked`.
3. After a blocked or failed step, do not stop: try each later step that can still be
   opened (the tabs, for instance) and take its screenshot. Go back or relaunch if needed.
4. Give each step one status, and be strict:
   - `pass`: you did it and the app did what the step expects;
   - `fail`: you did it and the app did something else, or an error;
   - `blocked`: you could not do it (missing data, an earlier step, only a sign-in page).
5. Budget: about 60 actions. Anything else you notice goes in `issues`, as usual.

In `findings.json`, add `steps` next to `issues`, with every step number once:
`"steps": [{"step": 1, "status": "pass", "screens": ["01"], "note": "one line: what you saw"}]`
Start `report.md` with the same list as a table. Never write a national ID, OTP or PIN
in `report.md` or `findings.json`.
