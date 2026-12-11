---
title: "User Management"
description: "The Owner, Admin, User and Accountant roles and what each can do, how you invite a new user from “Users” and who assigns which role, what to do with an expired invitation, how you remove a user, how you change a user's sign-in email with “Change email” in the ⋯ menu of their row, what “Email change pending” shows, when to use “Resend confirmation” or “Cancel email change”, what the activity history records, and who can export all account data or connect AI tools through DeskBoy MCP."
---

# User Management

DeskBoy supports **multiple users** per account. Each user has a role that defines exactly what they can do. Find it in the **user dropdown menu** (click the user icon at the top right → **"Users"**).

## Roles at a glance

**Owner**: Full control, including billing and the account itself.

**Admin**: Sets up and runs the business — properties, settings, connections and the team. Payments are made by the Owner.

**User**: The day-to-day work — bookings, invoices, declarations, check-in and cleaning.

**Accountant**: Sees bookings, documents, declarations, the Climate Resilience Fee page and the document register, and can export, without changing anything. Does not count toward your plan's user limit.

## Permissions in detail

| Action | Owner | Admin | User | Accountant |
|--------|:---:|:---:|:---:|:---:|
| View bookings, documents and declarations | ✅ | ✅ | ✅ | ✅ |
| Exports | ✅ | ✅ | ✅ | ✅ |
| Close a month and manage credit notes in the document register | ✅ | ✅ | ❌ | ❌ |
| Export all account data | ✅ | ❌ | ❌ | ❌ |
| Sync bookings | ✅ | ✅ | ✅ | ❌ |
| Issue documents | ✅ | ✅ | ✅ | ❌ |
| Submit AADE declarations | ✅ | ✅ | ✅ | ❌ |
| Guest check-in and cleaning | ✅ | ✅ | ✅ | ❌ |
| Add and edit properties | ✅ | ✅ | ❌ | ❌ |
| Settings | ✅ | ✅ | ❌ | ❌ |
| Connections (booking channels, invoicing provider, AADE) | ✅ | ✅ | ❌ | ❌ |
| DeskBoy MCP (connecting AI tools such as Claude and ChatGPT) | ✅ | ✅ | ❌ | ❌ |
| API keys and webhooks with guest details | ✅ | ❌ | ❌ | ❌ |
| Invite and remove Users and Accountants | ✅ | ✅ | ❌ | ❌ |
| Invite and remove Admins | ✅ | ❌ | ❌ | ❌ |
| View billing and receipts | ✅ | ✅ | ❌ | ✅ |
| Change plan, card and purchases | ✅ | ❌ | ❌ | ❌ |
| Activity history | ✅ | ✅ | ❌ | ✅ |
| Delete the account | ✅ | ❌ | ❌ | ❌ |

<Note>
Payments stay with the Owner, so no charge is ever made without them.
</Note>

## Inviting a new user

<Steps>
  <Step title="Go to Users">
    Click the user icon at the top right → **"Users"** → click **"Invite User"**
  </Step>
  <Step title="Enter email, name and role">
    Enter the new user's **Email** and **Name**, and select a **Role**. The Owner can assign Admin, User or Accountant; an Admin assigns User or Accountant.
  </Step>
  <Step title="Send the invitation">
    Click **"Send Invite"**. The user receives an email with an acceptance link that expires in **7 days**.
  </Step>
  <Step title="Accepting the invitation">
    The user clicks the link, creates an account (or signs in if they already have one), and gains access automatically.
  </Step>
</Steps>

<Note>
If you already belong to another DeskBoy account, accepting moves you to the new one: your access to the previous account ends and you sign in again.
</Note>

<Note>
If an invitation expires, you can copy the invite link with **"Copy link"** or revoke it with **"Revoke invite"** and send a new one.
</Note>

## Removing a user

1. Click the user icon at the top right → **"Users"**
2. Click **"Remove user"** next to the user
3. Confirm

Access is removed **immediately**.

<Warning>
The Owner can remove any user; an Admin can remove Users and Accountants. The Owner cannot be removed.
</Warning>

## Changing a user's email

When a user's email address changes, you change their sign-in email without having to remove them: they keep their name, phone number and their conversations with Nio.

<Steps>
  <Step title="Open the change">
    Click the user icon at the top right → **"Users"** → the **⋯** menu on the user's row → **"Change email"**.
  </Step>
  <Step title="Send the confirmation">
    Enter the **New sign-in email** and click **"Send confirmation"**. A confirmation message arrives at the new email.
  </Step>
  <Step title="The user confirms">
    The user clicks **"Confirm new email"** in the message, and again on the page that opens. From that moment they sign in with the new email; all their devices are signed out. The old email gets a notice with an undo that is open for 7 days (see [Signing in & security](/en/guides/sign-in)).
  </Step>
</Steps>

The confirmation link is valid for 7 days. Until then, the user signs in with their current email.

While the change awaits confirmation, **"Email change pending"** shows under the user's name, with the new email and until when the link is valid. In the **⋯** menu of their row:

- **"Resend confirmation"**: sends the message to the new email again, when the first one was lost. The deadline stays the same.
- **"Cancel email change"**: stops the change, for example when the new email was mistyped. The link that was sent no longer works.

<Note>
The Owner can change any user's email; an Admin can change the email of Users and Accountants. You change your own email from your **Profile** (see [Signing in & security](/en/guides/sign-in)).
</Note>

## Activity history

Every action on bookings and documents, every change to properties, settings and connections, every user invitation or removal and every sign-in email change is recorded with the user who performed it, so you always know who did what and when. An email change shows the old and the new email, and when it was undone, if it was.
