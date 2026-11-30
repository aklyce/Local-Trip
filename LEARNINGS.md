# Local Trip (INFO 253A, Group 8)
### Angel Klyce, Sohamm Joshii, Chesley Guo, and Henrik Zabel
# Original goal and what we achieved
Our original goal was to simplify short-trip planning. We wanted users to enter where they were leaving from, where they were going, and when they were traveling, then see the weather, nearby events, and travel distance in one dashboard. We also wanted users to save their plans and revisit them later.

We achieved that core goal. Users can create a trip, see information tailored to their destination and dates, and reopen the plan from **My trips**. We also expanded the original scope with curated getaways, driving and flight time estimates, a customizable packing list, and a homepage banner for upcoming-trip updates. We implemented the optional AI feature from our proposal so users can describe a trip in a sentence and have the app fill in the planning form. [Original proposal](https://github.com/aklyce/Local-Trip/blob/6c12d4a/PROPOSAL.md)

# What our project does
**Local Trip is a React web app for discovering, planning, and saving short trips.** It supports three main workflows.
- **Discover and plan.** Users can browse six curated getaways from Berkeley, filter them by category or distance, or try **Surprise me**. They can also choose their own cities and dates with autocomplete or use **Describe your trip** to fill in the editable form.
- **Explore and pack.** The trip dashboard shows an interactive route map, estimated drive and flight times, daily weather, nearby Ticketmaster events, and public holidays. For dates beyond the forecast window, it shows labeled historical weather when available. The packing list suggests items based on the trip and lets users add, remove, and check them off.
- **Save and revisit.** **My trips** lets users search, reopen, or delete saved plans and see their packing progress. Trips and previously loaded results are stored in the browser, with optional account sync when configured. The Discover page can flag forecast changes and newly listed events for upcoming saved trips.
[Project README](https://github.com/aklyce/Local-Trip/blob/6c12d4a/README.md)

# What we learned
One of our biggest lessons was that an API can return a successful response that still gives the user misleading information. For example, we initially expected the routing service to return an error when two destinations had no road connection. Instead, OSRM could snap a location to a road far away and return a route from there. We added a distance check so the app shows No road route when the nearest road is more than 25 kilometers from either location. We faced a similar challenge with weather. When a trip falls beyond the 16-day forecast window, we label the previous year’s weather as historical so users know what they’re looking at.

We also learned how to keep a React app usable when several services load at once. Weather, events, holidays, and routes each have their own loading and error states. If one request fails, the other sections can still load, and the app can keep the last successful result for the section that failed. Using IndexedDB through Dexie taught us another lesson about saving data. A weather request can finish while someone is editing their packing list, so we used a transaction to read the latest saved checklist before adding suggestions. That preserves the changes the user just made.

Finally, building **Describe your trip** showed us where AI fits into a form. A prompt like “Monterey this weekend” can save the user some typing, but relative dates still need to be resolved and checked. We made the suggested cities and dates editable and put them through the same validation as manual entries. That gave users a chance to catch a wrong date or destination before saving.

### Key Limitations and Learnings

The main limitations of AI integration were related to **computational performance and standardization**:

- **Browser compatibility:** WebLLM is not supported by Firefox.
- **Computational performance:** WebLLM takes a long time to process even simple tasks in Chrome and other supported browsers.
- **User experience:** Users expect fast conversion of input into structured data. Long processing times create unnecessary friction.

**Key takeaway:** Browser-based AI currently struggles to deliver the speed, compatibility, and consistency required for our use case.
