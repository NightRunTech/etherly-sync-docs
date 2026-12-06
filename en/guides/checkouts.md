---
title: "Checkouts & Statuses"
description: "What each booking status means and what to do, the actions Send, Draft, Retry, Skip and 'Issued outside DeskBoy', the 'Historical' label and the 'Booking received after check-out' confirmation, automatic sync with Hosthub (new bookings, changes, cancellations) the manual Refresh and the 'Provider not responding' indicator, cancelled bookings and the cancellation fee, the billing contact, a send that did not complete, bookings spanning two years, Sync with invoicing provider, Drafts issued at your provider, filters in Bookings."
---

# Checkouts & Statuses

A **checkout** corresponds to a completed booking from Hosthub — a guest stay that has ended or is expected to end. Each checkout follows a predictable lifecycle.

## Status reference

| Label | Meaning | What to do |
|-------|---------|------------|
| **Needs setup** | Property missing required configuration | Complete property setup under Settings → Properties. If the tooltip mentions the climate fee tax, pick it in the **Climate-fee tax** field on the property's card — you change it later under Settings → Tax details |
| **Due today** / **Upcoming** / **Overdue** | Ready to invoice; the label says when | Click **Send**, or wait for auto-invoicing |
| **Historical** | The booking reached DeskBoy after its check-out, so it may already have been invoiced elsewhere | Issued only manually: click **Send** and confirm in the "Booking received after check-out" window. The document is dated today. These bookings are not sent by automatic invoicing or automatic declarations. In a bulk send, if the selection contains such bookings, you are asked to confirm once for all of them. |
| **Invoiced** | Documents issued | None |
| **Invoiced**, with the label "Climate fee missing", "Payment missing" or "Payment and climate fee missing" | The Draft was finalized in Elorus and we did not find these documents. In this case DeskBoy does not issue them. | If you have not issued them, issue them in Elorus and press **"Sync from Elorus"**. The label goes away once they are found. |
| **Invoiced**, with the label "Changed after issue" | The booking channel moved the departure after the document was issued. The document is not changed automatically. | If needed, issue a supplementary one in your invoicing software for the extra nights. The cleaner app already shows the new departure. |
| **Partial** | The document was issued but a later step (payment or climate fee) didn't complete | Click **Retry** on the booking's row |
| **Waiting myDATA** | Accommodation invoice issued — myDATA has not yet indexed it for climate fee linking | Automatic retry in progress for about a day — no action required |
| **Manual review** | myDATA finalization did not complete after about a day of retries — or myDATA permanently rejected the accommodation document — or the property was assigned to a different invoicing organization after documents had already been issued for the booking — or a Draft was finalized in Elorus with an amount, nights or document type that no longer match the booking — or a document that looks like it belongs to the booking was found in Elorus | **myDATA:** you will receive an email notification — check in your invoicing application and retry myDATA submission manually. **Permanent myDATA rejection:** the document was not registered with myDATA. The reason is shown in the booking's send timeline; open the document in your invoicing application to see what to do. **Organization change:** assign the property back to the organization that issued the documents, then retry the send. **Changed Draft:** if you cancel the document in Elorus, along with the payment and the climate fee if you had issued them, press **"Sync from Elorus"** and the booking becomes ready to issue again. **Possible document:** press **Send** and choose one of the documents or a new one ([more](#pre-issue-check)). |
| **Split in two** | Booking spanning two calendar years | Not invoiced directly — two separate checkouts are created automatically |

## Booking actions {#booking-actions}

From the arrow next to the booking's button (on mobile, the card's button) you choose what happens to the booking. On a computer, hover over an option to see what it does; on mobile it is shown under each option. When an option isn't available, it says why.

| Action | What it does |
|--------|--------------|
| **Send** / **Send as Final** | Issues the stay document, the payment and the climate fee, transmitted to myDATA. Available from the departure day; before that, the booking's button sends a Draft. |
| **Send as Draft** | An accommodation document for review only, without payment or climate fee. It does not go to myDATA. It counts as a checkout. |
| **Send as Final**, on a draft | The draft is replaced by a final document with the booking's current details. If you already made it final in Elorus, the booking keeps that one and no second is issued. If the amount or nights changed in the meantime, or the booking was cancelled, it goes to "Manual review". |
| **Cancel Draft** | Deletes the draft in Elorus too; the booking is ready to send again. If the draft was already deleted in Elorus, the booking is simply cleared. |
| **Sync from Elorus** | In the booking's "Document" step. Checks what happened in Elorus: a draft made final there → the booking becomes "Invoiced"; a deleted draft → the booking is ready to send again. On an invoiced booking it brings in the payment and climate fee if you issued them there. |
| **Retry** | When a send didn't complete ("Partial"). Picks up from the failed step without issuing again what was issued. |
| **Skip** / **Undo skip** | The booking isn't invoiced, automatically or otherwise, isn't declared to AADE and isn't in the climate-fee return until you undo it. Not possible once it has a document or a submitted declaration. |
| **Issued outside DeskBoy** / **Issue from DeskBoy instead** | For a document you issued in another system, e.g. e-timologio. DeskBoy issues no documents but declares the booking to AADE. Undoing makes it ready to issue again while the declaration isn't submitted. |

## Automatic sync

DeskBoy syncs automatically with Hosthub at regular intervals. During each sync:

- **New bookings** are added immediately as checkouts
- **Changes** (dates, amounts, guest info) are updated automatically
- **Cancellations** are detected and the corresponding checkouts are marked as cancelled — only a cancellation fee you record gets invoiced (see below)

You can also trigger a **manual sync** at any time by clicking **Refresh** on the **Bookings** page.

If the indicator says **Provider not responding**, your booking provider is temporarily down. DeskBoy keeps retrying on its own and your bookings come in once it's back, so there's nothing you need to do.

## Cancelled bookings

Every cancelled booking stays in the list with a red **"Cancelled"** badge, placed on the **day of cancellation**, not on the original departure date. Opening its row, the cancellation date is shown in bold under **Booking details**. If documents had already been issued, the **send progress** keeps showing them with their IDs and dates: cancelling does not erase the issuance history, and you receive an **email notification** because action is needed from you.

**If you collected a cancellation fee** (the cancellation policy imposed a charge), open the booking row and enter the amount via the **pencil** on the "Cancellation fee collected" line (under Document details):

1. **Document**: a document is issued **for the cancellation fee only**, without Climate Resilience Fee and without transient tax, since no stay took place. Automatically by the day's auto-invoicing (if you enter the amount before the run time) or manually with the send button.
2. **AADE declaration**: the booking is declared as cancelled with the **fee amount**, the same as the document. You follow its progress under [Declarations](/en/guides/declarations).

A cancelled booking **without** a recorded fee simply stays visible for your records: it does not count toward the day's counter, no document is issued and nothing is declared to AADE.

<Warning>
**Automatic final AADE declaration** includes only cancelled bookings with a recorded cancellation fee. A credit note for a document already issued is created in your invoicing provider (e.g. Elorus).
</Warning>

## Skip / Undo skip

Stop auto-invoicing for a booking without deleting it. Useful when you want certain bookings excluded from automatic processing: they stay in the app marked **"Skipped"** and are not invoiced until you decide how to handle them.

<Tip>
For a permanent exclusion of an entire booking channel or a specific property, configure it in [Settings → Auto-Invoicing](/en/guides/auto-invoicing).
</Tip>

### Manual skip

From the arrow next to the booking's button (on mobile, the card's button) choose **"Skip"**. The booking shows **"Skipped"**. Not possible once the booking has a document or a submitted AADE declaration; the booking also leaves the climate-fee return. The booking stays skipped through subsequent syncs; you bring it back from the same menu with **"Undo skip"**. Who skipped or restored it and when is recorded in the activity history.

## Document issued outside DeskBoy {#issued-outside}

If you issue a booking's document elsewhere, e.g. an invoice in AADE's e-timologio, choose **"Issued outside DeskBoy"** from the arrow next to the booking's button (on mobile, the card's button). DeskBoy will not issue documents for the booking, but will still declare it to AADE and include it in the climate resilience fee form using the booking's amounts. Issue the climate resilience fee receipt in the same place where you issued the document.

Not offered when DeskBoy already has a document for the booking, including a draft. If you issued the document directly in Elorus, use [Sync with invoicing provider](#provider-sync): it records the document itself. If the booking was skipped, marking it lifts the skip. **"Issue from DeskBoy instead"** makes it ready to issue again while its AADE declaration isn't submitted.

<Note>
"Skip" also excludes the booking from the AADE declaration. Use it only for bookings that will not be declared.
</Note>

## Billing contact (Business Contact)

Checkouts that issue an **invoice** require a **billing contact** — the _Business Contact (Required for Invoice)_ field in the checkout's expanded row. Click the field to open the search and pick a contact from Elorus.

To change an **already saved** contact, click **Change**: the search opens **without deleting** the existing contact. The new contact is saved only when you select it — if saving fails, the search stays open and the previous contact remains untouched.

<Tip>
If you opened the search by mistake, the previous contact appears as an option below the search field — select it to keep it unchanged. The suggestion hides once you start typing and reappears if you clear the text.
</Tip>

## When a send does not complete

Once you press **send**, the app follows the job and tells you how it ended:

- **If the send fails**, a notification shows the reason. The booking stays in the same status, so you can send again once you have fixed the underlying problem.
- **If the send is taking a while**, a notice tells you it continues in the background. Refresh the list shortly to see the final result.

The details stay recorded in the **send progress**: expand the booking row and the failed step is shown with a **"Show error"** link that opens the full message.

<Tip>
The next morning's **daily report** also summarises the bookings that need attention.
</Tip>

## Bookings spanning two years

If a booking spans two calendar years (e.g., Dec 28, 2024 → Jan 3, 2025), the system handles it automatically: two separate checkouts are created (one per year) with amounts split proportionally per night. Each checkout is invoiced in the correct fiscal year.

<Note>
The year-end split happens automatically as long as the switch in Advanced settings is on — and it is on by default.
</Note>

## Amount format

Amounts appear in the Greek convention: a dot for thousands and a comma for decimals, with the currency symbol at the end — for example **2.345,87 €**.

<Note>
The format only affects how you see the amount on screen. The amount issued on the document and declared to AADE is the same.
</Note>

## Document that may already have been issued {#pre-issue-check}

Before sending a booking, DeskBoy checks Elorus for a stay document that was issued outside DeskBoy and looks like it belongs to this booking. This way two documents are not issued for the same stay.

When you press **Send**, for the bookings where a document that looks like the same one is found, the window **"Are there already documents for this booking?"** opens, one booking at a time. Next to each document you see what matches the booking (**Same amount**, **Same name**, **Same booking code**, **Same day as check-out**) and how likely it is to belong to the booking. With **Open in Elorus** you see it at the provider. Choose one of the two:

- **one of the documents**, if it belongs to the booking. You press **Link to** the document; it is linked to the booking and no new one is issued. A Draft can be linked only after it is finalized in Elorus.
- **New document from DeskBoy**, if none belongs to the booking. If you choose a new document and one of those already at the provider did belong to the booking, two documents will have been issued for the same booking.

With **Cancel send** the booking is not sent.

In automatic invoicing, if the amount and the name or booking code match, DeskBoy does not issue a document and the booking moves to **Manual review**. Press **Send** and choose as above.

If the check cannot be done, the booking is not sent, so that no document is issued without the check. Try again shortly.

## Sync with invoicing provider {#provider-sync}

Sync is useful when a document was issued manually in your invoicing provider, outside the app: it brings that information into the app, so the short-term rental declaration and the Climate Resilience Fee form work correctly. From the **⋮** menu next to the **Refresh** button, the **Sync with invoicing provider** option checks the documents that exist in your invoicing app for the month you select. Anything that appears to have been issued outside the app is shown **grouped per booking** — stay document and climate fee receipts together, when they are linked to each other or point to the same booking. If the booking already has a document issued through the app, you will see a **Possible duplicate issuance** notice so you can check it in the provider.

With the **Sync** button, the booking's documents are recorded: the booking becomes **"Invoiced"**, the climate fee receipts are added to the Climate Resilience Fee form ([more](/en/guides/climate-fee)), and auto-invoicing will not issue duplicate documents. If the set does not include a climate fee receipt, you can issue it right afterwards from the app. With **Ignore**, the whole set of documents is marked as reviewed.

The Drafts issued at your provider section shows the drafts you finalised at your provider. The Sync button updates the booking and brings in the payment and the climate fee.

For a document in a system DeskBoy doesn't read, e.g. e-timologio, choose ["Issued outside DeskBoy"](#issued-outside). Syncing also lifts the booking's skip.

## Filtering & Search

In **Bookings** you can filter checkouts by:
- **Status** (under “More filters”): “Normal”, “Failed”, “Skipped”, “Cancelled”. Each box shows or hides its category; cancelled bookings are hidden by default. To see only cancelled bookings, leave only “Cancelled” checked.
- **Property** — a single property, a [property group](/en/guides/property-groups) or a connection
- **Date range** (checkout date)
- **Skipped** (yes/no)

The **Property** filter works as in every list: checkbox selection per property or per [group](/en/guides/property-groups#groups-on-other-screens), with search, and with nothing selected you see all properties. The selection is remembered and also applies on the [Declarations](/en/guides/declarations) page, so you don't have to pick it twice.

Cancelled bookings are hidden from the list by default, so you only see the ones that need action. Bring them back by checking “Cancelled” under **More filters → Status**. Your choice is remembered across sessions.

In the **Departures today** tab, properties are shown grouped, provided you have created groups; properties not assigned to any group go to the "Ungrouped" group at the end. The **Upcoming**, **History** and **All** tabs show bookings in a single chronological order.
