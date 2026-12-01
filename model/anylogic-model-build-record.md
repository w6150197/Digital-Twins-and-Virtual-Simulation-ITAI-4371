# Lab 2 — AnyLogic skeleton (week of Mon Nov 9, 2026)
Prepared 2026-11-10 (evening, America/Chicago) for Annette Bazan, Ying Yang Twins.
Built straight from the Lab 1 five-block architecture draft delivered 2026-10-30 and the locked proposal (2026-10-28/29). This is a skeleton draft to check against the actual Lab 2 rubric and Diondra's AnyLogic setup — not rubric-confirmed or submission-ready.

## The one question it has to answer (unchanged)
During a Friday 6–10 PM peak, if Lane 2 is out 45 minutes, does average wait exceed 15 minutes, and how many fewer groups finish by 10 PM?

## Parameters — use these exact numbers
- Window: Friday 18:00–22:00 (4 hours)
- Arrivals: ~1 group every 30 minutes (fictional/assumed, per proposal)
- One game per group: 45–60 minutes in lane play
- Queue: first-come, first-served
- Lanes: ResourcePool capacity 2 (Lane 1 + Lane 2)
- Fault (NOT in this skeleton — see Step 7): Lane 2 unavailable 19:00–19:45, capacity 2 → 1

## Steps — in order, Annette's preferred broken-down style

### Step 1 — New model, one agent type
1. New AnyLogic model, Process Modeling Library.
2. One agent type: `Group` (one group = one party arriving together).
3. Set model time to hours, and the run window to 18:00–22:00.
- Done when: the model opens with an empty Main and a `Group` agent type.

### Step 2 — Source: groups arrive
1. Add a `Source` block, agent type `Group`.
2. Arrival rate: 1 group per 30 minutes for the 18:00–22:00 window.
3. Record which arrival setting you used (e.g. rate vs. interarrival time) in the model notes — the proposal only says "~1 every 30 minutes", so write down the exact choice.
- Done when: a test run creates about 8 groups over the 4-hour window.

### Step 3 — Queue: first-come, first-served
1. Add a `Queue` block after Source.
2. Set it to FIFO / first-come, first-served.
3. This is where wait time is measured — average time in queue is the headline output.
- Done when: groups that arrive while both lanes are busy wait here, in arrival order.

### Step 4 — Lane play: ResourcePool + Delay
1. Add a `ResourcePool` named `Lanes`, capacity 2.
2. Add `Seize` (seize 1 unit from `Lanes`) → `Delay` (45–60 minutes, uniform) → `Release`.
   - Lab 1 mapping was: Lane play = ResourcePool + Delay. If Diondra prefers the single `Service` block instead, that is the same thing (seize + delay + release in one block) — pick one and note it.
3. Do NOT add the Lane 2 fault yet.
- Done when: a group seizes a lane, spends 45–60 minutes, releases it, and the next waiting group takes it.

### Step 5 — Sink: checkout & exit
1. Add a `Sink` block after Release.
2. Connect: Source → Queue → Seize → Delay → Release → Sink.
- Done when: every group that finishes a game reaches the Sink, and the flow matches the Lab 1 diagram: Arrival → Check-in → Queue → Lane play → Exit.

### Step 6 — Outputs: record these four
Add these to the model (dataset / statistics, or a simple table Diondra sets up):
1. Average wait in queue (minutes) — the 15-minute test.
2. Max queue length (groups).
3. Lane utilization (ResourcePool `Lanes`, % busy over 18:00–22:00).
4. Groups completed by 22:00 (Sink count), plus groups still in the system at 22:00.
- Done when: one run prints all four numbers.

### Step 7 — Fault placeholder only (for Checkpoint week, Nov 23)
1. Do NOT wire the fault into the Lab 2 baseline run — the baseline must be a clean 2-lane run to compare against.
2. Leave a labelled placeholder in the model notes: "Fault test: Lane 2 down 19:00–19:45, capacity 2 → 1, pinsetter jam — add in Checkpoint week."
3. That is Michael's fault-test data week (front-loaded Mon–Wed Nov 23, around Thanksgiving Thu Nov 26).
- Done when: the baseline runs clean and the fault is written down, not switched on.

## Smoke test (5 minutes, before calling Lab 2 done)
1. Run with 1 group only: it should wait ~0 minutes, play 45–60 minutes, and reach the Sink.
2. Run the full 18:00–22:00 window: about 8 groups arrive, and Sink count + still-in-system = arrivals.
3. If a group waits while a lane sits idle, the Seize/Queue link is wrong — check that first.

## Who does what
- Diondra (AnyLogic lead) + CJ (support): build Steps 1–6 in AnyLogic.
- Annette (Lead POC, documentation/system architecture): keep this sheet as the Lab 2 record, note the exact arrival and Delay settings Diondra used, and file the four outputs from Step 6.
- Michael: fault-test data stays with Checkpoint week, not Lab 2.

## Still open — do not treat as settled
- Diondra's check of the Lab 1 diagram's 1:1 AnyLogic mapping is still unconfirmed (asked 2026-11-10 evening; no reply yet). If she changes a block in Step 3–4, update this sheet to match — the skeleton follows the Lab 1 blocks as delivered.
- The Canvas proposal paste is still unconfirmed. Lab 2 does not depend on it, but the final delivery does.
- Next on the timeline: Lab 3 + baseline run, week of Nov 16; Checkpoint fault test, week of Nov 23.
