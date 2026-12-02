# C.R.I.S.P.+

**A Windows app that tracks credit, retirement, investments, bills, income and vehicle costs, kept on your own computer.**

> This repository is a **showcase only**. It contains screenshots and a description. The source code is not published, and no license to use, copy, modify or redistribute the program or anything here is granted. See [Rights](#rights).

![The C.R.I.S.P.+ Dashboard: alerts at the top, then a net worth chart that follows five lines over twelve months.](images/dashboard.png)

## What it does

C.R.I.S.P.+ is for one person who wants to see a spread-out financial picture in one place: several credit cards and loans, retirement and brokerage accounts, recurring bills, income and one or more vehicles. Once a month you type in each balance. The program keeps the history and shows what changed.

### See everything on one Dashboard

The Dashboard shows alerts first, such as a bill due soon, a card above your own utilization limit, or a vehicle service that is overdue. Below them are the net worth trend, how net worth is made up, and a card for each section. You can drag the cards into the order you like, and each alert can be dismissed for the session or for the month.

### Follow your money through Money Flow

Money Flow draws where income goes each month: from each income source into checking and savings, then out to credit card payments, investment and retirement contributions, and bill categories down to single bills. Layouts can be saved, the diagram can be dragged and zoomed, and the labels can show dollars, percent of income, or nothing at all.

![Money Flow: income sources on the left flow through checking and savings to cards, investments, retirement, bill categories and single bills.](images/money-flow.png)

### Track what a vehicle really costs

Each vehicle has fuel fill-ups with efficiency, a maintenance log with service history, insurance policies with renewal dates, tolls, and registration dates. The Ownership Cost tab adds up fuel, maintenance, insurance and tolls by month and over time, with one date slider that sets the months shown in every graph on the tab.

![Vehicle Ownership Cost: a stacked bar graph of cost by month, with each bar's total above it and a date slider above the graph.](images/vehicle-costs.png)

### See where fuel and service money went

The Spending Map draws each fuel place as a circle and each maintenance shop as a square, sized by what was spent there. A heat view shows where spending is concentrated, and the same places are listed beside the map. Places are drawn at the middle of their ZIP area, or at a pin you set yourself. The map is a built-in outline and loads nothing from the internet.

![The Spending Map: circles for fuel places and squares for maintenance shops on an outline of the United States, with a list of the same places and amounts beside it.](images/spending-map.png)

### Open any account for its history

Every credit card, loan, retirement account, investment and spending account has its own page. A credit card page shows its balance and rate history, how much of the limit is used, the minimum payment and auto-pay, with tabs for rates, history and documents.

![A credit card page: balance and rate history chart, credit limit, minimum payment, auto-pay and a utilization bar that shows the limit has been passed.](images/credit-card.png)

### Print a report

The report gathers a month, quarter, year or custom range into one printable document. You choose which sections to include, save the selection as a preset, and pick the paper size. Each section shows its change since the period before.

![The report builder: choices for period and sections, then the start of the report with a summary box for each section showing its change on the prior month.](images/report.png)

### And smaller things

- Log This Month, and Log Several Months to enter, lock and unlock up to six months at a time
- A Due Dates Calendar that combines bills, card and loan payments, tax dates and income deposits
- Recurring bills grouped by category, with the account that pays each one and auto-pay
- Income sources with bonuses and deposit accounts; a source moves to "Ended income" after its end date
- Calculators for loan payoff, debt snowball, balance transfer and retirement readiness
- FICO score history, tax records and key dates, and documents attached to the accounts they belong to
- Global search, light and dark themes, and one number and date format used everywhere
- A password on the database file, with a recovery key

## How it was built

- Planned in writing first: a product requirements document, a UI/UX specification and a brand book.
- Every change is a numbered backlog item with the owner's decisions recorded, and a changelog and session log record what changed and why.
- Built to a written coding standard and a written database standard, with a vetted list of outside services so nothing is added unreviewed.
- Each screen is drawn as a mockup and approved before it is built.
- Tested with a large automated suite (about 1,870 interface tests and about 470 tests of the program's core), plus a sweep that opens every page at the smallest window width and at larger text sizes to catch cut-off text, and a print check of the report.
- Releases are cut on the owner's decision: the version is raised, the changelog entry is written in a fixed format, a pull request is reviewed and merged, and a tagged build produces the single Windows program file.

<details>
<summary>Dark theme</summary>

![Dashboard in the dark theme.](images/dashboard-dark.png)

![Money Flow in the dark theme.](images/money-flow-dark.png)

![Vehicle Ownership Cost in the dark theme.](images/vehicle-costs-dark.png)

![The Spending Map in the dark theme.](images/spending-map-dark.png)

![A credit card page in the dark theme.](images/credit-card-dark.png)

![The report builder in the dark theme.](images/report-dark.png)

</details>

## Status

- **Status:** in development. In daily personal use by its owner; not publicly released and not code-signed.
- **Version:** 0.59.0 (2026-12-02). The last version built and run as a Windows program is 0.58.0 (2026-10-31). Version 0.59.0 has been tested automatically and in a rendered view, but not yet as a built Windows program.
- **Platform:** Windows, as a single portable program file with no installer.
- **My role:** Product owner and designer: set the goals, made every decision, approved every design and reviewed every change; the code and documents were written with an AI assistant.
- **Download:** none offered.
- **AI assistance:** Built with AI assistance: the owner directed the work and Claude, an AI assistant, wrote the code and documents under that direction.
- **About the screenshots:** all data shown is fictional. The screenshots were taken from the program's interface with invented data in place of a real database, so no window frame is shown. The program's optional internet lookups were off, and nothing was loaded from the internet.

## Rights

Copyright © 2026 [[Giovanni Cosentino]]. **All rights reserved.**

The program, its source code, design and documentation are proprietary. The text and images in this repository are for viewing only. No permission is granted to copy, modify, merge, publish, distribute, sublicense, sell, or create derivative works without prior written permission. See [LICENSE](LICENSE).

## Contact

[[GCosentino@zoho.com]]
