<h1 align="center">Alief Ryanto Rahman</h1>

<p align="center">
  <strong>Informatics Engineering Student · Android &amp; Full-Stack Web Development</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/alief-ryanto-rahman-9706b3288/"><img alt="Connect on LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" /></a>
  <a href="https://kue-tradisional.vercel.app/"><img alt="Live bakery demo" src="https://img.shields.io/badge/Live%20demo-0F766E?style=for-the-badge&amp;logo=vercel&amp;logoColor=white" /></a>
  <a href="https://github.com/lifrmn?tab=repositories"><img alt="Browse all repositories" src="https://img.shields.io/badge/Repositories-24292F?style=for-the-badge&amp;logo=github&amp;logoColor=white" /></a>
</p>

I build mobile and web applications for small businesses and schools. Two questions behind my recent projects: **How can a cashier keep taking orders offline?** And **which packages should a driver load when they can't all fit?**

## [Kasir Cafe](https://github.com/lifrmn/Kasir-Cafe) · Offline checkout

`Kotlin` `Jetpack Compose` `Go` `PostgreSQL` `React`

The Android app sends each sale to a Go API. If the connection fails, the app saves the request on the device so the cashier can move on to the next customer.

```mermaid
flowchart LR
    A[Android checkout] --> B[Go API]
    B -->|Confirmed| C[Save sale locally]
    B -->|Network error| D[(Pending sales)]
    D -->|Retry on refresh| B
    classDef queue fill:#0f766e,stroke:#115e59,color:#fff
    class D queue
```

On refresh, the app retries queued sales before fetching the transaction history. It removes a queued sale after saving the confirmed transaction locally. If the network drops again, the remaining requests stay in the queue.

[Kotlin queue](https://github.com/lifrmn/Kasir-Cafe/blob/main/android/app/src/main/java/com/kasircafe/pos/data/repository/impl/TransactionRepositoryImpl.kt) · [Go transaction service](https://github.com/lifrmn/Kasir-Cafe/blob/main/backend/internal/service/transaction_service.go) · [React sales dashboard](https://github.com/lifrmn/Kasir-Cafe/blob/main/dashboard/src/pages/DashboardPage.tsx)

## [Smart Route](https://github.com/lifrmn/Smaer-ruote) · Delivery planning

`Python` `Flask` `SQLite` `Geoapify`

I split delivery planning into two decisions: **what to load** and **which stop to visit next**. A knapsack solver selects packages within the weight limit. The route planner then compares greedy search, dynamic programming, and backtracking using road distances.

### Why the highest-value package can be the wrong choice

With 1 kg of capacity, package A is worth 9 points on its own. Packages B and C fit together and score 13. Run this example from the Smart Route project root:

```python
from smart_route.planning import Cargo, knapsack

packages = [
    Cargo("A", weight_units=8, value=9),
    Cargo("B", weight_units=6, value=7),
    Cargo("C", weight_units=4, value=6),
]

load = knapsack(packages, capacity_units=10)  # 1 unit = 100 g
assert load.ids == ["B", "C"]
assert load.value == 13
```

For small routes, I check the exact solvers against every possible stop order. Separate API tests verify that a map service outage produces an explicit error rather than a fabricated route.

[Planning algorithms](https://github.com/lifrmn/Smaer-ruote/blob/main/smart_route/planning.py) · [Solver tests](https://github.com/lifrmn/Smaer-ruote/blob/main/tests/test_planning.py) · [API tests](https://github.com/lifrmn/Smaer-ruote/blob/main/tests/test_api.py)

## More projects

| Project | What I built | Explore |
| --- | --- | --- |
| [UMKM Kue Tradisional](https://github.com/lifrmn/UMKM-Kue-Tradisional) | A Next.js bakery storefront with payment receipt uploads and scheduled pickup. | [Live demo](https://kue-tradisional.vercel.app/) · [Order API](https://github.com/lifrmn/UMKM-Kue-Tradisional/blob/main/app/api/orders/route.ts) |
| [NF](https://github.com/lifrmn/NF) | An NFC payment prototype with separate React Native hooks for card scanning and payment processing. | [Scanner](https://github.com/lifrmn/NF/blob/main/src/hooks/useNFCScanner.ts) · [Payment flow](https://github.com/lifrmn/NF/blob/main/src/hooks/usePayment.ts) |
| [Sistem Penilaian Sekolah Dasar](https://github.com/lifrmn/Sistem-Penilaian-Sekolah-Dasar-main) | A primary school gradebook that exports a summary and one Excel worksheet per subject. | [ExcelJS export](https://github.com/lifrmn/Sistem-Penilaian-Sekolah-Dasar-main/blob/main/src/app/%28backend%29/api/dashboard/export-excel/route.ts) |
| [KICAU-MANIA](https://github.com/lifrmn/KICAU-MANIA-) | A webcam experiment that uses MediaPipe to trigger a GIF and audio when a fingertip touches the nose. | [Hand tracking](https://github.com/lifrmn/KICAU-MANIA-/blob/main/hand_tracking_nose.py) |

I've also worked on private attendance and booking systems, including checks for overlapping reservations.

---

[Connect on LinkedIn](https://www.linkedin.com/in/alief-ryanto-rahman-9706b3288/) · [Portfolio source](https://github.com/lifrmn/Lif_Portofolio) · [All repositories](https://github.com/lifrmn?tab=repositories)
