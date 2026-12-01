# Digital Twins and Virtual Simulation — ITAI 4371

**Ying Yang Twins** · Houston City College
Annette Bazan (Lead POC, documentation & system architecture) · Diondra (AnyLogic modeling) · CJ (3D/USD asset) · Michael (fault-test data, validation, presentation support)

## The project

A small digital twin of a two-lane bowling workcell — Lanes 1–2, front-desk check-in, and the waiting area — built over one semester from modular components: an architecture diagram, a discrete-event simulation, a 3D spatial asset in OpenUSD, a fault-injection test, and a data-governance note.

## The one question it answers

During a Friday 6–10 PM peak, if Lane 2 is out for 45 minutes, **does the average wait exceed 15 minutes — and how many fewer groups finish by 10 PM?**

## Architecture

Physical Asset (two lanes, ball return, front desk) → Sensors (check-in log, lane status, pinsetter fault signal — modelled inputs at this stage, not live telemetry) → Data Pipeline (arrivals ~1 group per 30 minutes, one game per group at 45–60 minutes, first-come first-served) → Virtual Model (AnyLogic simulation + BallReturn_01 USD asset) → Actuation / Feedback (the staffing and lane-assignment decisions the wait-time answer informs; the twin advises, it does not actuate machinery).

The simulation flow: Arrival → Check-in → FCFS Queue → Lane Play (ResourcePool, capacity 2) → Exit. The fault test takes Lane 2 out from 19:00 to 19:45 (pinsetter jam), dropping capacity from 2 to 1.

## Repository contents

- `model/` — the AnyLogic model documentation and build record (the model archive / cloud link is listed in the capstone submission)
- `documents/` — course deliverables, including the Lab 5 world-foundation-models and twin-security report (the capstone's optional Isaac Sim / Cosmos extension)
- Asset: **BallReturn_01** — the ball-return mechanism (rails, supports, chute, housing, balls), built in Blender with metric scale applied (1.0) and Thing_Number_Part naming, exported as ASCII OpenUSD (.usda)

## Honest status

This is a proof-of-concept course twin. Its parameters are fictional planning assumptions (no operating alley data was available to the team), its sensors are modelled inputs rather than live telemetry, and its results are reported from the team's own model runs with the assumptions stated alongside them.
