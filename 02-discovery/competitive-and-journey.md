# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Diego, the Urban Doorstep Driver
- **Goal, what is this user ultimately trying to achieve?:** Complete every stop on time and move to the next one without delay.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Slow core action: Marking a stop delivered takes 3 taps across 3 screens (BUG-2055), at a doorstep, in the rain, holding a package.
Buried basics: Start Route and Mark Delivered sit 2-3 levels deep (BUG-2079). A 6-year driver adds that he uses Start Route about 30 times a day and it is buried under features he never touches (UXR-11).
Unreliable proof: Proof-of-delivery photo uploads fail about 35% of the time with no confirmation, so drivers retake them (BUG-2061).
- **External tools, the outside platforms or tools the user is forced to use:** 1. Texting instead of tapping "Delivered"

Steps: hands over the package, skips the 3-screen flow, texts the dispatcher, moves to the next stop.
Why it's inefficient: one action becomes two, done by two people. The dispatcher must update the status manually, and a text isn't a timestamped, geotagged delivery event, so the platform has no reliable record.

2. Working around buried basics

Steps: faces Start Route and Mark Delivered under 2-3 levels of menus, then pays that cost or avoids the app, and the avoided updates go through the text channel from step 1.
Why it's inefficient: at about 30 uses a day (UXR-11), a few seconds of navigation add up to minutes per shift. Each bypass also trains him to open the app less.
Caveat: UXR-11 comes from a different driver, so this is a composite detail.

3. Retaking proof-of-delivery photos

Steps: takes the photo, uploads it, gets no confirmation either way, retakes it, and repeats up to three times.
Why it's inefficient: it adds time at the door. Repeated uploads also load an already weak connection, which can worsen the failures, and he may still not know whether proof arrived.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Delivers the package and skips the 3-screen "Mark Delivered" flow.
Texts the dispatcher that the stop is done.
Retakes the proof photo until he hopes it uploaded, then moves on.
- **Core frustration, the exact moment the process feels most “broken”:** The moment: standing at the doorstep, package in one hand, in the rain, facing the 3-screen "Mark Delivered" flow, and giving up on it.
- **The evidence, a specific quote or behavior from the research that proves this:** Proof of Diego's Core Frustration
The quote (primary evidence)

"To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead."
UXR-01, Diego, delivery driver, 3 years

This one quote carries all three things your slide needs: the context (rain, doorstep, one hand), the friction (three screens), and the behavior (texting instead).
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html): <img width="1536" height="776" alt="image" src="https://github.com/user-attachments/assets/b36120e4-061c-4482-8997-18bb0020d83a" />

