# Last Page
A single-device paper recovery desk for school notebook drives. Built for the Rethinking Waste track at Arbiter Hacks V1.

## Run
Open index.html in a modern browser, or serve the directory on a static host such as GitHub Pages. No build, API key, login, server, tracker or external assets. Use a stable HTTPS address for browser storage. For GitHub Pages, put index.html at the repository root and publish main / (root).

## Reproduce the demo
1. Select Demo data and Reset demo. The library and art room contributed 46 A4 and 25 A5 sheets. After three notebooks were bound, 57 A5 sheets remain.
2. Add 12 A4 sheets from Classroom. Stock rises to 81. Try binding five notebooks. The form must reject it.
3. Bind four for After-school class. One sheet remains. Delivered stays at zero.
4. Confirm the after-school handoff, then the reading club handoff. The rate changes from 56.7% to 99.3%. Seven books contain 140 of 141 A5 equivalents.
5. Export CSV. Simulated rows are labelled SIMULATED. Switch to My drive to start with a separate ledger.

## Field protocol
Use one coordinator device. Remove private writing before collection. Accept only clean, double-blank A5 sheets and full A4 sheets yielding two usable halves. Exclude damaged sheets. Use separate covers and binding supplies. Confirm only complete handoffs. Split a partial order into smaller batches before binding. Undo reverses the most recent event. For CSV totals, group by action. Do not sum intake, binding and delivery together.

My drive uses localStorage on the current browser and origin. It does not synchronise across devices. Private browsing or clearing storage may erase records. Export CSV regularly. CSV is a reporting format, with no re-import feature. Demo resets on reload.

## Limits and credits
Hand-offs are self-reported. Delivered sheets do not establish actual usage, avoided emissions or avoided paper purchases. No real-world pilot is claimed. Original concept based on collecting leftover notebook sheets for school workshops. OpenAI ChatGPT assisted with design, generated the implementation and prepared tests, documentation and the demo. No third-party runtime libraries.
