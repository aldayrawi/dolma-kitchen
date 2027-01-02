# Improvements

## Done
- Customer reviews: verified by order number and phone, picked 4 and 5 star comments shown as a selection (never as the full set), kitchen replies, direct link `#rate-<order>`. No public average, because only picked reviews are shown.
- Order summary on the confirmation screen: the day asked for, the items with quantities, then the total. It is taken from the request that was sent, and shows no name, phone, address or notes. A long order opens at the top.
- Sold-out notice in the cart: when an item saved in the cart is marked unavailable, one line at the top of the cart names what was removed. It clears when the cart is closed or the order is sent. Display only, nothing changes in the request.
- Delivery day check: the form now accepts the same days as the order function (tomorrow to 90 days ahead, by Jordan's date even if the phone is set to another country). A day too far ahead gets its own message with the last day and the kitchen's phone, instead of "pick tomorrow or later". Messages are always ours in Arabic, not the browser's.
- Item sold out while ordering: when the order function answers 409, the menu is read again, the sold-out item leaves the cart by name, and the new total is shown next to the send button. Everything typed stays. It never resends by itself, and saves no customer details on the device. If the menu cannot be read or nothing changed, the old message stays.
- WhatsApp way out when an order cannot be sent: on a server error (500 and above) the message says the order is not confirmed and points to the WhatsApp button, after the function's own message if it sent one. With no answer (lost connection or timeout) it says "try again" first and WhatsApp second, because the order may have been saved. The button used to open below the edge of the screen, so the cart now scrolls to it. Nothing is sent or opened by itself. 400, 409 and 429 keep their text.
- WhatsApp from the start when the kitchen's server cannot be reached: if the last menu request failed (error status, lost connection or its 20 second timeout), the open cart shows one calm line and the WhatsApp button before sending, and both stay while the customer types. The send button keeps working. Opening the cart again after a failure reads the menu once more and hides both if it answers. An empty menu is not a failure, and a normal day looks the same as before.
- Phone number check: the form now uses the order function's own rule, so a number the function would refuse is caught before sending. The message says what is wrong (empty, too short, too long, missing first 0, or not 077/078/079) and the phone field gets the focus. Numbers from abroad still pass, what is sent did not change, and nothing is checked while typing.

## Ideas approved by the manager (do the first one next)
1. **The security desk task the owner approved on 2026-12-28.**
   - Why and how: the details are in the task list on the private office page, in its "how" field. This repo is public, so do not write them in this file or in a pull request.
   - If you cannot reach that page or the service, leave it and note here that it is still waiting.
   - 2026-12-29: still waiting. It is outside what this maintainer may change, so it needs the owner.
   - 2026-12-30: still waiting, same reason.
   - 2026-12-31: still waiting, same reason.
   - 2027-01-01: still waiting, same reason.
   - 2027-01-02: still waiting, same reason.

## Ideas
- Show each form message right under its field. Today all of them show near the send button. At 390 wide with only 420 of height left (about what a phone keyboard leaves), the phone field is visible but its message is below the edge.

## Needs a decision
- Order notifications: the saved order has both `email_status` and `whatsapp_status` as `not configured`, so the kitchen gets no alert for a new order and has to check the `orders` table. Which one should be set up, email or WhatsApp? It needs a secret in Supabase, so only the owner can do it.
- The Supabase project was found paused on 2026-12-31, so the order form could not save orders. The owner has to restore it from the Supabase dashboard, and decide how to keep it from pausing again. This maintainer does not restore it. Still paused on 2027-01-02.
