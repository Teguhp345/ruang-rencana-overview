# Key decisions

A selection from the project's decision log, which has 109 entries. Each one lists the choice and the reason.

## Product

**A guest link has two levels.**
The general link shows the invitation. RSVP needs the guest's personal link, so answers always belong to a real guest.

**Old invitation links keep working.**
When a couple changes their names, the link changes too. Earlier links are kept as aliases, so messages already sent to guests do not break.

**No RSVP deadline.**
RSVP stays open until the wedding day ends. A daily job then marks unanswered guests as not attending and labels the answer as automatic. The couple can still change it.

**Guest photos stay on the guest's device.**
The photo frame feature runs in the browser. Nothing is uploaded, which is simpler and better for privacy.

## Data

**Budget status is calculated, never stored.**
An item's spending is the sum of its paid expenses. There is no second number that can go out of date.

**Money is stored as whole rupiah.**
No decimals and no rounding errors.

**Wedding IDs are ULIDs, and public links use random tokens.**
URLs cannot be guessed by counting up.

## Architecture

**Laravel owns the message queue. The WhatsApp service only sends.**
Pacing, daily limits and status live in one place, and the service can be replaced without touching business rules.

**An unknown result is never re-sent.**
A message that is stuck while sending becomes failed after five minutes, because it may already have arrived. Setup problems, such as a stopped service, put the message back in the queue instead.

**The browser uploads straight to storage.**
Photos are compressed in the browser and sent with a short-lived signed URL. The API server never handles the file.

**Google login never takes over an unverified account.**
If an email account exists but was never verified, the user has to verify it or reset the password first.

## Delivery

**Each environment has its own XSRF cookie name.**
Production's cookie was also visible on the staging subdomain and caused random 419 errors. The first answer was a workaround. Separate names fixed the cause.

**A failed release does not affect users.**
Each deployment builds a new release and switches over only when it is ready. If the health check fails afterwards, the code rolls back.
