# Improvements

## Done
- Customer reviews: verified by order number and phone, picked 4 and 5 star comments shown as a selection (never as the full set), kitchen replies, direct link `#rate-<order>`. No public average, because only picked reviews are shown.
- Order summary on the confirmation screen: the day asked for, the items with quantities, then the total. It is taken from the request that was sent, and shows no name, phone, address or notes. A long order opens at the top.
- Sold-out notice in the cart: when an item saved in the cart is marked unavailable, one line at the top of the cart names what was removed. It clears when the cart is closed or the order is sent. Display only, nothing changes in the request.
- Delivery day check: the form now accepts the same days as the order function (tomorrow to 90 days ahead, by Jordan's date even if the phone is set to another country). A day too far ahead gets its own message with the last day and the kitchen's phone, instead of "pick tomorrow or later". Messages are always ours in Arabic, not the browser's.
- Item sold out while ordering: when the order function answers 409, the menu is read again, the sold-out item leaves the cart by name, and the new total is shown next to the send button. Everything typed stays. It never resends by itself, and saves no customer details on the device. If the menu cannot be read or nothing changed, the old message stays.

## Ideas approved by the manager (do the first one next)
1. **The security desk task the owner approved on 2026-12-28.**
   - Why and how: the details are in the task list on the private office page, in its "how" field. This repo is public, so do not write them in this file or in a pull request.
   - If you cannot reach that page or the service, leave it and note here that it is still waiting.
   - 2026-12-29: still waiting. It is outside what this maintainer may change, so it needs the owner.
   - 2026-12-30: still waiting, same reason.
2. **When an order cannot be sent because of the server, point the customer to the WhatsApp button that is already there.**
   - Why: when the order function answers with a server error and no message of its own, the customer reads only "ما انبعت الطلب. جرب مرة ثانية." The WhatsApp button appears below it, with the whole order already written in it, but nothing says so, and trying again may keep failing. The manager reproduced this with a mocked server at 360 and 1280. An error message should offer a way forward: https://www.nngroup.com/articles/error-message-guidelines/
   - How: only for a status of 500 and above, make the text say that the order was not confirmed and that they can send it with the WhatsApp button below, with what they typed already in it. If the function sent its own message, keep it (it may hold the kitchen's phone) and add the WhatsApp sentence after it. Leave 400, 409 and 429 as they are. Text only: never open WhatsApp or send anything by itself, do not change the button's number or text, and do not promise a reply time.
   - A timeout or a lost connection is different: the order may have been saved. There, do not say it did not arrive; keep "try again" first, because the same request id stops a double order, and name WhatsApp second.
   - Check: connection lost, 500 with and without a message, 540, a timeout, 400, 409, 429 and a normal order. The WhatsApp link still holds the items and the fields. 360 and desktop, no page errors, no sideways scroll.

## Ideas

## Needs a decision
- Order notifications: the saved order has both `email_status` and `whatsapp_status` as `not configured`, so the kitchen gets no alert for a new order and has to check the `orders` table. Which one should be set up, email or WhatsApp? It needs a secret in Supabase, so only the owner can do it.
