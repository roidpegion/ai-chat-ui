# Lumen UI prototypes

Design prototypes for Lumen, a dark work assistant. Everything here is design only: nothing connects to Outlook, Teams or any other service, and all people, companies and messages are made-up examples.

## Files

| File | What it is |
|---|---|
| `assistant.html` | The current direction: an assistant that reads Outlook, Teams and the calendar. Items can open as an inline preview or in a reader panel that grows out of the card. |
| `concepts.html` | The earlier chat-style prototype with the same Graphite Sand look, kept for reference. |
| `data-workbench.html` | Prism Bench, a data workbench in its own bold look (violet, cyan and lime aurora, glass panels). An analyst agent works in the background, with no chat: it pulls data, analyses it and drops reads into a KPI inbox. Layout: menu and settings, KPI inbox, analysis reader, action menu. Keys: J/K, R, D, P, A, /, Ctrl K. |
| `research-desk.html` | Folio, a research desk in a warm editorial look (paper and ink, serif type, broadsheet masthead). Same four-column layout as Prism Bench. A reading agent works in the background: it reads reports, filings, papers and transcripts and writes a brief for each, with quotes, claim grades and a map of the pages it read. You approve (rubber stamp), flag, highlight or ask for a re-read. Keys: J/K, A, R, D, F, H, /, Ctrl K. |
| `ops-console.html` | Pebble Ops, an incident console in a soft clay look (pastel 3D, puffy shadows, a blob mascot whose eyes follow the cursor). Same four-column layout. An on-call agent, Pebble, works in the background: it triages alerts, links them to deploys, reads the logs and drops incidents into the inbox with a best guess, a blast radius and a timeline. You acknowledge, roll back, run the runbook, escalate or resolve (with confetti). Keys: J/K, A, B, R, E, U, X, Ctrl K. |
| `threat-desk.html` | Watchpost, a threat-hunting workbench in a dark stealth carbon look (graphite carbon panels, one orange accent, HUD corner brackets, a radar sweep). Same four-column layout. A hunting agent, Warden, works in the background: it sweeps hosts, sign-ins and network flows and raises detections with an attack chain, an events chart, its read with evidence, a host map, indicators and a timeline. You isolate, disable, block, re-hunt, escalate, mark a false positive or close (with a CONTAINED stamp). Keys: J/K, I, D, B, H, E, F, C, Ctrl K. |
| `review-desk.html` | Albedo, a code review workbench in a dark look lit by white light (true black, a light source and beams from above, white rim light on the panels, a light trace around the selected card, Geist type). Same four-column layout. A review agent, Ray, works in the background: it reviews pull requests, runs the checks and writes findings with diffs and suggested fixes, plus a performance comparison, the changed files and an activity log. You approve, request changes, apply Ray's fixes (the checks then re-run), ask for a review or merge (merge stays blocked until blockers and failing checks are gone). Keys: J/K, A, R, F, C, P, S, M, Ctrl K. |
| `experiment-lab.html` | Umbra, an A/B experiment lab in a dark eclipse look (a black disc with a warm white corona behind the panels, slow-turning streamers, Instrument Serif headings). Same four-column layout. An analysis agent, Iris, works in the background: it reads each test and writes a call with the lift and its interval, the chance to beat control, a lift-over-time chart, variants, a segment interval plot, guardrails and a timeline. You ship the winner (blocked unless B wins and every guardrail holds), stop, extend, ramp to 100%, re-analyse or post the readout. Keys: J/K, S, X, E, A, T, H, Ctrl K. |
| `invoice-desk.html` | Lune, an invoice audit desk in a dark moonlight look (a moon with a halo, twinkling stars, a shooting star, cool silver-blue light, Sora type). Same four-column layout. An audit agent, Vesper, works in the background: it runs a three-way match on each invoice (purchase order, goods receipt, invoice) and flags bank changes, duplicates, price variances, missing receipts and split invoices, with the matched lines, checks, billing history and a timeline. You approve (blocked while a check blocks payment), hold, verify bank details by phone, request a credit note, dispute, reject or re-audit. Keys: J/K, A, H, V, C, D, X, R, Ctrl K. |
| `beam-chat.html` | An earlier chat design: cyan and blue light beams drift behind a left sidebar, a centered thread and a floating composer. |
| `pristine-chat.html` | An earlier chat design: a clean, motion-first layout with a left sidebar, a centered thread and a floating composer. |
| `canvas-chat.html` | Chat beside a shared document. Select a paragraph to tighten, expand or ask about it; every edit makes a version you can view or restore. |
| `voice.html` | Voice mode: a living orb shows listening, thinking, speaking and muted, with live captions, a transcript drawer and an end-of-call summary. Scripted, no microphone. Keys: Space, P, C, T, Esc. |
| `group-chat.html` | Team chat with the assistant as a room member. Type @ to mention; @Lumen answers, and its summaries can be added to the room brief (decisions, action items, files). |

## How to view

Open either file in a browser (double-click it). Each file is self-contained, with its CSS and JavaScript inline. It needs internet only for the Geist font from Google Fonts and falls back to the system font without it.

## Design notes

- Look: Graphite Sand. Warm charcoal background, pale sand accent, faint animated light beams, film grain.
- Type: Geist and Geist Mono.
- Motion tokens: `--ease-out: cubic-bezier(.22, 1, .36, 1)` for text and panels, `--spring: cubic-bezier(.34, 1.56, .64, 1)` for objects such as the sidebar pill and popovers. New content fades in from a soft blur.
- Built in plain HTML, CSS and JavaScript so it is quick to change. A production build would port it to React, for example with Tailwind and Motion.
