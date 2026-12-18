# AI Use-Case Brief: Matatu & Boda Boda Route Delay / Breakdown Risk

- **The problem:** Unpredictable transit delays and vehicle breakdowns disrupt daily commuters, students, and informal-sector workers who rely on matatus and boda bodas.
- **The prediction:** Predict the probability of a trip being delayed by more than 15 minutes (or flag high-risk maintenance windows) before departure.
- **The data:** Historical GPS trip times, weather/rainfall logs, road-incident reports, and vehicle service records from county transport feeds, mapping APIs, and fleet operators.
- **The paradigm:** Supervised learning (classification for on-time vs. delayed/high-risk; regression if predicting exact delay minutes), because past trips have recorded delay outcomes to learn from.
- **The risks:** Sparse GPS coverage in rural or low-income corridors could bias predictions, causing the system to underestimate delays or penalize underserved routes.