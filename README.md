<h1 align="center">Alief Ryanto Rahman</h1>

<p align="center">
  <strong>Informatics Engineering Student · Full-Stack Web &amp; Android Development</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/alief-ryanto-rahman-9706b3288/">LinkedIn</a> ·
  <a href="https://kue-tradisional.vercel.app/">Live bakery demo</a> ·
  <a href="https://github.com/lifrmn/Lif_Portofolio">Portfolio source</a> ·
  <a href="https://github.com/lifrmn?tab=repositories">All repositories</a>
</p>

I build web and mobile applications for small businesses and schools. I work across the stack, from Android checkout screens and web dashboards to the APIs and databases behind them.

## Technical focus

| Area | Technologies | What I build |
| --- | --- | --- |
| Mobile | Kotlin, Jetpack Compose, React Native | Offline checkout and NFC card scanning |
| Web | TypeScript, React, Next.js, Tailwind CSS | Sales dashboards, storefronts, and grading tools |
| Backend & data | Go, Python, Flask, PostgreSQL, SQLite, Prisma | Transaction APIs, delivery planners, and reporting tools |

## Selected projects

### [Smart Route](https://github.com/lifrmn/Smaer-ruote) · Delivery planning

I used the knapsack algorithm to select packages within a vehicle's load limit. The planner then compares three ways to order stops using road distances from Geoapify: greedy search, dynamic programming, and backtracking.

**How I check the results:** On small examples, the tests compare the exact algorithms against every possible route. API tests also verify that the planner returns an error rather than an invented route when the map service is unavailable.

[Route planner](https://github.com/lifrmn/Smaer-ruote/blob/main/smart_route/planning.py) · [Algorithm tests](https://github.com/lifrmn/Smaer-ruote/blob/main/tests/test_planning.py) · [API tests](https://github.com/lifrmn/Smaer-ruote/blob/main/tests/test_api.py)

### [Kasir Cafe](https://github.com/lifrmn/Kasir-Cafe) · Offline-first point of sale

The Android checkout queues sales locally when the network is unavailable. Refreshing the transaction list retries pending sales before fetching the latest records from the Go API. Managers can track daily sales in a React dashboard.

[Offline queue](https://github.com/lifrmn/Kasir-Cafe/blob/main/android/app/src/main/java/com/kasircafe/pos/data/repository/impl/TransactionRepositoryImpl.kt) · [Transaction service](https://github.com/lifrmn/Kasir-Cafe/blob/main/backend/internal/service/transaction_service.go) · [Sales dashboard](https://github.com/lifrmn/Kasir-Cafe/blob/main/dashboard/src/pages/DashboardPage.tsx)

### [NF](https://github.com/lifrmn/NF) · NFC payment prototype

I separated card scanning from payment processing in two React Native hooks. The payment flow checks the card's status before submitting a transfer request to the backend.

[Card scanning](https://github.com/lifrmn/NF/blob/main/src/hooks/useNFCScanner.ts) · [Payment flow](https://github.com/lifrmn/NF/blob/main/src/hooks/usePayment.ts)

### [Sistem Penilaian Sekolah Dasar](https://github.com/lifrmn/Sistem-Penilaian-Sekolah-Dasar-main) · Student assessment

Primary school teachers can manage grades by subject and semester under Indonesia's Kurikulum Merdeka curriculum. A single Excel export combines a summary with individual worksheets for each subject.

[ExcelJS report generator](https://github.com/lifrmn/Sistem-Penilaian-Sekolah-Dasar-main/blob/main/src/app/%28backend%29/api/dashboard/export-excel/route.ts)

### [UMKM Kue Tradisional](https://github.com/lifrmn/UMKM-Kue-Tradisional) · Online bakery storefront

Customers can order traditional cakes, upload proof of payment, and schedule pickup. Sellers manage the menu and incoming orders from a single dashboard.

[Try the storefront](https://kue-tradisional.vercel.app/) · [Order processing](https://github.com/lifrmn/UMKM-Kue-Tradisional/blob/main/app/api/orders/route.ts)

## Other work

- **Private projects:** I’ve worked on attendance reporting and booking systems that check for overlapping reservations.
- **Computer vision:** [KICAU-MANIA](https://github.com/lifrmn/KICAU-MANIA-) uses OpenCV and MediaPipe to play a video when a fingertip touches the nose.
