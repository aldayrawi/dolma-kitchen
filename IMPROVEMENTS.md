# Improvements

## Done
- Customer reviews: verified by order number and phone, picked 4 and 5 star comments shown as a selection (never as the full set), kitchen replies, direct link `#rate-<order>`. No public average, because only picked reviews are shown.
- Order summary on the confirmation screen: the day asked for, the items with quantities, then the total. It is taken from the request that was sent, and shows no name, phone, address or notes. A long order opens at the top.
- Sold-out notice in the cart: when an item saved in the cart is marked unavailable, one line at the top of the cart names what was removed. It clears when the cart is closed or the order is sent. Display only, nothing changes in the request.
- Delivery day check: the form now accepts the same days as the order function (tomorrow to 90 days ahead, by Jordan's date even if the phone is set to another country). A day too far ahead gets its own message with the last day and the kitchen's phone, instead of "pick tomorrow or later". Messages are always ours in Arabic, not the browser's.
- Item sold out while ordering: when the order function answers 409, the menu is read again, the sold-out item leaves the cart by name, and the new total is shown next to the send button. Everything typed stays. It never resends by itself, and saves no customer details on the device. If the menu cannot be read or nothing changed, the old message stays.
- WhatsApp way out when an order cannot be sent: on a server error (500 and above) the message says the order is not confirmed and points to the WhatsApp button, after the function's own message if it sent one. With no answer (lost connection or timeout) it says "try again" first and WhatsApp second, because the order may have been saved. The button used to open below the edge of the screen, so the cart now scrolls to it. Nothing is sent or opened by itself. 400, 409 and 429 keep their text.

## Ideas approved by the manager (do the first one next)
1. **The security desk task the owner approved on 2026-12-28.**
   - Why and how: the details are in the task list on the private office page, in its "how" field. This repo is public, so do not write them in this file or in a pull request.
   - If you cannot reach that page or the service, leave it and note here that it is still waiting.
   - 2026-12-29: still waiting. It is outside what this maintainer may change, so it needs the owner.
   - 2026-12-30: still waiting, same reason.
   - 2026-12-31: still waiting, same reason.
2. **Show the WhatsApp button from the start when the kitchen's server cannot be reached.**
   - Why: if the server is down, the customer still fills in the whole form, presses send and only then sees another way to order. The manager tried it with a mocked server at 360: when the server answers with an error, or does not answer at all, the open cart says nothing before sending, and with no answer the customer waits 20 seconds after pressing send. The page already asks the server for the menu when it opens, so it can know earlier. Tell people the status early: https://www.nngroup.com/articles/visibility-system-status/
   - How: remember whether the last menu request failed (an error status, a lost connection or its timeout; an empty or partial menu is not a failure). `fresh()` returns false both for "failed" and for "nothing sold out", so keep these apart. If it failed, show one calm line in the cart and the WhatsApp button that is already there, for example "الطلب من الموقع ممكن يكون واقف هسه. بتقدر تبعت طلبك على واتساب." Keep the send button working, because the menu can fail while orders work. Keep the button visible while they type (`changed()` hides it today), and keep its text up to date with the form. Read the menu once more when the cart is opened after a failure, and hide the line and the button if it answers.
   - Do not send or open anything by itself, do not change the number, prices or request, and do not promise a reply time.
   - Check: menu 500, 540, lost connection, slow answer and timeout; server back when the cart opens again; a normal day (nothing new shows at all); order sent while the menu failed; empty cart; 409; the WhatsApp text holds the items and fields. 360, 390 and desktop, no page errors, no sideways scroll.

## Ideas

## Needs a decision
- Order notifications: the saved order has both `email_status` and `whatsapp_status` as `not configured`, so the kitchen gets no alert for a new order and has to check the `orders` table. Which one should be set up, email or WhatsApp? It needs a secret in Supabase, so only the owner can do it.
- The Supabase project was found paused on 2026-12-31, so the order form could not save orders. The owner has to restore it from the Supabase dashboard, and decide how to keep it from pausing again. This maintainer does not restore it.
