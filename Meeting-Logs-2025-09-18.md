## Attendees

* Ji Hyeok Kang (2019-12731)
* Chang A Kim (2021-10023)
* Hyeon Seob Kim (2020-16032)
* Seung Woo Baek (2021-14506)
* Hyun Jin Lee (2021-11308)

---

## Agenda

1. Refining the proposal for submission (reflecting TA feedback)
2. Defining the concrete format of “Tomorrow’s Fortune” content
3. Confirming initial extension ideas (technical depth + stronger link to daily Saju)
4. Planning Iteration 1 scope, timeline, and role distribution

---

## Key Decisions

* **Core Feature & Flow:** Users upload daily photos → At 10 PM, the system generates and delivers the next day’s personalized Saju Fortune Card.
* **Photo Themes:** To strengthen the credibility of tomorrow’s fortune, users will be guided to upload **Saju-specific themes** (e.g., AR-based “energy collected,” sun position, OOTD, meal of the day, special places).
* **Immediate Feedback Issue:** Fortune will **not** appear instantly after upload; instead, photos accumulate throughout the day (4–5 prompts) and the fortune is revealed at a fixed time (22:00). To keep engagement, gamified elements like gauges or chakra collection may be used.

* **Iteration Roadmap Draft:**

  * Iter 1 → Basic Saju Fortune Card
  * Iter 2 → AR integration
  * Iter 3–5 → Social and advanced personalization features

---

## Action Items

* [ ] Draft the **Refined Proposal** integrating feedback by **Sep 19**.
* [ ] Explore **open-source/academic references** for metadata preprocessing methods.
* [ ] Iteration 1 scope, schedule, and role division to be finalized on **Sep 21**.

---

## Discussion Notes

* AR camera interaction suggested as the main way to **collect personal data with joy**.
* Metadata must be processed beyond simple LLM calls → need structured pipeline (GPS, timestamps, image context).
---

## Next Meeting

* **Date & Time:** 2025-09-21, 8:00 PM
* **Location/Platform:** In-person (Team meeting room)
