---
title: "Auto-Invoicing"
description: "Enabling it and the Execution time from Checkouts, which bookings are auto-invoiced, the cancellation check before issuing, the daily report, the standalone climate fee at the rate change, per-channel and per-property settings under Channels, tax ID lookup and the booking split at period changes under Advanced."
---

# Auto-Invoicing

Auto-invoicing runs **once daily** at an **Execution time** you choose, automatically invoicing all bookings that meet the eligibility criteria.

## Enabling auto-invoicing

<Steps>
  <Step title="Go to Checkouts">
    Select **Checkouts** from the sidebar.
  </Step>
  <Step title="Enable the toggle">
    Above the checkouts table, find the **"Automatic invoicing"** toggle and enable it.
  </Step>
  <Step title="Set the Execution time">
    The **"Execution time"** field appears. Select the time you want auto-invoicing to run each day. The setting saves automatically.
  </Step>
</Steps>

## Eligibility criteria

During auto-invoicing, only bookings that meet **all** of the following are processed:

| Criteria | Required state |
|----------|---------------|
| Booking status | Ready to send, or a draft awaiting final send |
| Skip | Not skipped |
| Property | **On** (enabled) |
| Booking | Not cancelled |
| Account | Active |

The day's drafts are replaced by final documents.

## What is NOT auto-invoiced

- Bookings that are not ready to invoice: **“Needs setup”**, **“Invoiced”**, **“Partial”**, **“Split in two”**, **“Waiting myDATA”**, **“Manual review”**
- Skipped bookings (manually or via a disabled channel)
- Bookings belonging to **Off** properties
- Cancelled bookings

To exclude **individual bookings**, use [Skip](/en/guides/checkouts#skip--undo-skip). To exclude **an entire property** (e.g. if that property is invoiced directly in the invoicing platform), set it to Off in [Properties](/en/guides/properties#turning-invoicing-on-and-off).

## Booking check before issuing

Immediately before a document is issued, the app confirms directly with your booking channel that the specific booking still stands — beyond the criteria in the table above.

- If the channel reports the booking **has been cancelled**, issuing stops and the booking is marked as cancelled. The reason appears in the daily report.
- If the channel **does not respond** at that moment, issuing is **postponed** and retried later.

This way a cancellation made after the last sync does not end up as a document. The check applies to Hosthub connections.

## Execution results

After each auto-invoicing run, the status of each booking is updated automatically in the **Checkouts** table (e.g. **“Invoiced”**, **“Partial”**). If you have the **daily report** enabled (from Team Management), you also receive an email with a summary of invoiced and uninvoiced checkouts.

<Note>
If no bookings are ready to invoice at execution time, auto-invoicing completes without doing anything — no error is generated.
</Note>

## Climate Resilience Fee for stays that cross a rate change

When a stay crosses the date on which the Climate Resilience Fee rate changes (e.g. 31 March → 1 April), the booking stays whole. On the last night of the first period, a fee receipt for that period's nights is issued automatically, with no accommodation document, so that it is declared in the correct month, in line with the AADE guidance. At checkout, the accommodation document and the fee receipt for the remaining nights are issued.

**Example**: a booking from 28 March to 3 April, 6 nights, with €600 accommodation.

| Issued | Accommodation document | Fee receipt |
|--------|------------------------|-------------|
| **31 March** | — | winter period, 4 nights |
| **3 April** (checkout) | €600 | summer period, 2 nights |

The first period's receipt is issued automatically even if you send your documents manually, so don't issue it again at your provider. Both receipts appear on the [Climate Resilience Fee](/guides/climate-fee) page, each in the month it was issued.

<Note>
If your accountant prefers a different handling of the rate change (e.g. issuing all documents at checkout), the DeskBoy team can adjust it. Contact us.
</Note>

## Combining with manual sends

Auto-invoicing and manual sends **work seamlessly together**:

- Bookings you've already sent won't be re-sent
- You can send at any time, independently of the auto-invoicing schedule
- Disabling auto-invoicing leaves all bookings in the app — you can still send them manually

## Per-channel settings

In **Settings → Channels** you configure, for each booking channel (Airbnb, Booking.com, Phone, Booking engine, etc.):

All channels start enabled; disable any you do not want invoiced automatically.

- **Auto-invoicing** — when you turn the switch off, the channel's bookings that haven't been sent yet and depart today or later are marked **Skipped** and are not invoiced automatically; so is every new booking from that channel. When you turn it back on, those departing today or later are restored. Any booking you skipped or restored manually is never changed.
- **Rent payment method** — how the channel pays you out; used in Short-Term Rental declarations.
- **Climate Resilience Fee collection** — whether the fee is collected with the booking or on site during the stay.

The **Booking engine** row covers bookings from your own website (e.g. a booking engine), so they are configured independently from **Phone** (manual entries).

### Per-property settings

From a channel row's **⋮ → Per-property settings** menu, you can set a different value for a specific property — e.g. a different payment method for one property only. Any property setting left as **"Same as channel"** automatically follows the channel's setting; anything you set explicitly overrides it for that property only.

## Advanced settings (Settings → Advanced)

### AADE — Tax ID lookup

When you create a new company for an invoice, you only enter its VAT number; the name, tax office and address are filled in from AADE.

It needs an **Access Code** and a **User Password**: special codes you create once at AADE, only for this lookup.

1. Sign in to AADE's [«Διαχείριση Ειδικών Κωδικών»](https://www1.aade.gr/sgsisapps/tokenservices/protected/displayConsole.htm) (Special Codes Management) application.
2. If your business is a legal entity, press **«Επιλογή Ρόλου»** (Select role), choose to act as the legal entity's representative and pick the company's VAT number.
3. Under **«Διαθέσιμες Υπηρεσίες»** (Available Services) choose **«Αναζήτηση Βασικών Στοιχείων Μητρώου Επιχειρήσεων - Δημιουργία Ειδικού Κωδικού»** (Business Registry lookup — create special code) and create the codes.

Then, in **Settings → Advanced**, section **AADE - VAT Number Lookup**, enter them and press **Test Connection and Save**.

### Period change — Booking split

The switch **Automatic split at period changes**. Bookings that run into a new year or another climate fee season are split into two documents on 31/12, 31/3 and 31/10. Those departing on 1/1, 1/4 or 1/11 are issued whole the day before.

With automatic invoicing, on 31/12 these documents are issued at 18:00, so that any cancellations made that day can come through first. If the Execution time is between 19:00 and 23:00, they are issued at that time.

Without automatic invoicing, you send the document yourself that day from today's bookings.

We suggest keeping it on, so that each document is issued within the period it covers. Ask your accountant what applies to your business.

## Changing the execution time

Change the **Execution time** at any point from the **Checkouts** page (same toggle). The change saves automatically and takes effect from the next execution.
