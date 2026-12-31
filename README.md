<a href="https://teamunit.dev"><img src="https://raw.githubusercontent.com/LukiPigna/LukiPigna/main/shots/unit-board.jpg" width="100%" alt="Unit's board of building jobs, grouped by stage, with the money in each stage."></a>

# Unit: a whole business in one app

Unit is an app for businesses in Argentina. A builder, a club, a beauty salon or an accounting firm starts with its trade already set up, and keeps customers, quotes, jobs and payments in the same place.

Manuel Corcos and I founded Unit in December 2025. There are two of us, and between us we design, build and run all of it.

**[See it at teamunit.dev](https://teamunit.dev)**

> The code is private. These screens come from the public site and show sample data. The app is in Spanish.

## From the quote to the payment

<table>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/LukiPigna/LukiPigna/main/shots/unit-quote.jpg" width="100%" alt="A new quote, with the customer, the items, taxes and payment terms."><br><b>1. Quote.</b> Items, taxes and payment terms, ready to send.</td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/LukiPigna/LukiPigna/main/shots/unit-job.jpg" width="100%" alt="The record of a job, with its customer, dates, amount and linked payments."><br><b>2. Job.</b> Customer, dates, amount and everything linked to it.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/LukiPigna/LukiPigna/main/shots/unit-invoice.jpg" width="100%" alt="Issuing a type B invoice through ARCA from inside the app."><br><b>3. Invoice.</b> Issued through ARCA, Argentina's tax agency.</td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/LukiPigna/LukiPigna/main/shots/unit-payment.jpg" width="100%" alt="A board of payments grouped by status, from pending to paid."><br><b>4. Payment.</b> What is owed, what was asked for and what came in.</td>
</tr>
</table>

## How the pieces fit

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#f3f4f0"
    primaryBorderColor: "#b3301c"
    primaryTextColor: "#1b1816"
    lineColor: "#d4553f"
    useGradient: false
    dropShadow: "none"
---
flowchart TB
    T["Template<br>by trade"] --> L["Lists, views and<br>automations"]
    L --> R["Record"]
    F["Public form<br>link or QR code"] --> R
    R --> I["ARCA invoice<br>type A, B or C"]
```

- **More than 50 templates by trade**, each with its own lists, views and automations.
- **Invoices from any record.** Types A, B and C, through ARCA.
- **Forms with a link and a QR code.** What a customer fills in arrives as a record.

**Stack:** Next.js 16, React, Tailwind CSS, Clerk and Vercel.

We also build custom systems. The one for ArgenINTA has [its own case study](https://github.com/LukiPigna/argeninta-case-study).

[Portfolio](https://lucaspignataro.teamunit.dev) · [CV (PDF)](https://lucaspignataro.teamunit.dev/Lucas-Pignataro-CV.pdf) · [lucaspignataro@proton.me](mailto:lucaspignataro@proton.me)
