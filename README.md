# Regularz Queue Engine

Live order wait times for **Regularz**, an Android app for ordering cafe food and drinks for pickup.
I owned the queue engine in a team of seven (Software Engineering Project 3, Singapore Institute of Technology).

**Stack:** C++20 · Python (FastAPI) · Kotlin (Android) · Firebase / Firestore · CMake · Jenkins

> The team code lives in a private school repository. This page explains what I built, how it works, and what I learned.

![Order screen with live wait time](<img width="242" height="504" alt="Screenshot 2026-11-27 202814" src="https://github.com/user-attachments/assets/ae3c0357-2c4b-4487-8fac-62c1b17fca64" />
)(<img width="248" height="514" alt="Screenshot 2026-11-27 202947" src="https://github.com/user-attachments/assets/3f76d3a4-1c67-4477-999e-c1edef531e51" />)(<img width="249" height="513" alt="Screenshot 2026-11-27 202910" src="https://github.com/user-attachments/assets/c9f9999c-df57-4420-8dd7-b060f3f922a5" />)

## The problem
Customers ordering ahead need to know when their order will be ready. The first version gave everyone a fixed estimate at checkout: the slowest item's prep time. It ignored how many orders were already waiting, so during a lunch rush the estimate was badly wrong.

## The constraints
- The kitchen and the barista work **in parallel**, each with a set number of preparation slots that the vendor can change.
- Some items are ready-made, some are cooked to order, and drinks go to a different station.
- Real prep times differ from the menu's defaults, and they change when the shop is busy.
- The server is a small Linux machine (2 cores, 4 GB RAM), and Firestore's free tier limits how many reads we can make per day.

## What I built
- **Backlog-based ETA model.** Each station plans its open orders across its slots: items already started hold a slot until they should finish, and waiting items take the earliest free slot, oldest order first. An order is ready when its slowest item is.
- **Learned prep times per store.** A plain average for the first 5 completed orders of an item, then a weighted moving average (75% old, 25% new). Readings under 20% of the expected time are ignored, and readings over 3× are capped. Averages are saved per menu item in Firestore.
- **Peak-period handling.** A station counts as busy when its waiting items exceed 2× its slots, and calm again at 1× or less. While busy, it uses separate busy-time averages, and the app shows "Busy right now, may take longer".
- **A separate C++ process.** The Python server starts the engine and talks to it with JSON lines over stdin/stdout. I chose this over a pybind11 binding so a crash in the engine can't take the server down, and so the C++ can be built and tested on its own.
- **Live updates in the app.** Ready times recalculate on every new order and vendor action, and every 30 s in the background. The Android order screen refreshes every 10 s and shows a Kotlin countdown.

## What I tested
- Unit tests for the planner, learning and peak periods (14 tests for peak periods alone), run with CTest.
- A worked example: 4 orders on 2 slots give ready times of 180, 180, 360 and 360 seconds.
- The tests run on every push through the team's Jenkins pipeline.

## What failed
- **Renamed statuses broke the tests.** When the team standardised order statuses (PAID → QUEUED, IN-PROGRESS → PREPARING), my tests still used the old names and failed in CI.
- **We hit Firestore's daily read limit.** The app's 10-second refresh, with several order screens left open during testing, used up the free quota in a day.
- **Per-line "Start" buttons.** The vendor screen starts every unit of a line at once, so the engine can show more items cooking than there are slots.

## What I changed
- Updated the tests and the engine to use the shared status names everywhere, and added the status mapping in one place.
- Passed recommendations to the team to cut reads: close idle order screens, and query only open orders.
- Documented the per-line limitation and raised a per-item Start/Finish change with the vendor-app owner.

## What happened
- The engine is running on the team's server, and customers see a queue-aware ready time instead of a fixed estimate.
- All CTest tests pass, and the build is green on Jenkins.

## Contact
Ken Nixon · nixonken.nk@gmail.com · [LinkedIn](https://linkedin.com/in/nixon-ken)
