# Improvements

## Done
- Customer reviews: verified by order number and phone, picked 4 and 5 star comments shown as a selection (never as the full set), kitchen replies, direct link `#rate-<order>`. No public average, because only picked reviews are shown.
- Order summary on the confirmation screen: the day asked for, the items with quantities, then the total. It is taken from the request that was sent, and shows no name, phone, address or notes. A long order opens at the top.
- Sold-out notice in the cart: when an item saved in the cart is marked unavailable, one line at the top of the cart names what was removed. It clears when the cart is closed or the order is sent. Display only, nothing changes in the request.
- Delivery day check: the form now accepts the same days as the order function (tomorrow to 90 days ahead, by Jordan's date even if the phone is set to another country). A day too far ahead gets its own message with the last day and the kitchen's phone, instead of "pick tomorrow or later". Messages are always ours in Arabic, not the browser's.
- Item sold out while ordering: when the order function answers 409, the menu is read again, the sold-out item leaves the cart by name, and the new total is shown next to the send button. Everything typed stays. It never resends by itself, and saves no customer details on the device. If the menu cannot be read or nothing changed, the old message stays.
- WhatsApp way out when an order cannot be sent: on a server error (500 and above) the message says the order is not confirmed and points to the WhatsApp button, after the function's own message if it sent one. With no answer (lost connection or timeout) it says "try again" first and WhatsApp second, because the order may have been saved. The button used to open below the edge of the screen, so the cart now scrolls to it. Nothing is sent or opened by itself. 400, 409 and 429 keep their text.
- WhatsApp from the start when the kitchen's server cannot be reached: if the last menu request failed (error status, lost connection or its 20 second timeout), the open cart shows one calm line and the WhatsApp button before sending, and both stay while the customer types. The send button keeps working. Opening the cart again after a failure reads the menu once more and hides both if it answers. An empty menu is not a failure, and a normal day looks the same as before.

## Ideas approved by the manager (do the first one next)
1. **The security desk task the owner approved on 2026-12-28.**
   - Why and how: the details are in the task list on the private office page, in its "how" field. This repo is public, so do not write them in this file or in a pull request.
   - If you cannot reach that page or the service, leave it and note here that it is still waiting.
   - 2026-12-29: still waiting. It is outside what this maintainer may change, so it needs the owner.
   - 2026-12-30: still waiting, same reason.
   - 2026-12-31: still waiting, same reason.
   - 2027-01-01: still waiting, same reason.
2. **Check the phone number the same way the order function does, and say what is wrong.**
   - Why: the form only asks for 10 digits or more, but the order function is stricter. The manager tried it with a mocked server at 360, 390 and 1280: a number with extra digits (07 and 14 digits in all) and one starting with 069 both pass the form and are sent. By its code, the function then refuses them with "رقم التلفون مش صحيح.", without saying what is wrong, and the page does not move to the phone field. Specific messages are easier to fix than general ones: https://baymard.com/blog/adaptive-validation-error-messages
   - How: in `bad()`, use the function's own rule. After Arabic digits are turned into 0-9, other characters removed and a leading 00 dropped: a Jordanian mobile is 077, 078 or 079 and 10 digits in all, or 962 and then the same number with or without its 0. Any other number must not start with 0 and has 10 to 15 digits, so a customer abroad can still order. Say what is wrong in simple Arabic, for example too short, too long, or "رقم الموبايل بيبدأ بـ077 أو 078 أو 079", and focus the field as now.
   - Do not refuse any number the function accepts, do not change what is sent, and do not check while they are still typing. Do not change the function.
   - Check: 079/078/077 with 9, 10 and 11 digits, 075, a landline, +962 and 00962 with and without the 0, a foreign number, spaces and dashes, Arabic digits, empty; a normal order; the WhatsApp text; 360, 390 and desktop, no page errors, no sideways scroll.

## Ideas

## Needs a decision
- Order notifications: the saved order has both `email_status` and `whatsapp_status` as `not configured`, so the kitchen gets no alert for a new order and has to check the `orders` table. Which one should be set up, email or WhatsApp? It needs a secret in Supabase, so only the owner can do it.
- The Supabase project was found paused on 2026-12-31, so the order form could not save orders. The owner has to restore it from the Supabase dashboard, and decide how to keep it from pausing again. This maintainer does not restore it. Still paused on 2027-01-01.
