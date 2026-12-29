# Improvements

## Done
- Customer reviews: verified by order number and phone, picked 4 and 5 star comments shown as a selection (never as the full set), kitchen replies, direct link `#rate-<order>`. No public average, because only picked reviews are shown.
- Order summary on the confirmation screen: the day asked for, the items with quantities, then the total. It is taken from the request that was sent, and shows no name, phone, address or notes. A long order opens at the top.
- Sold-out notice in the cart: when an item saved in the cart is marked unavailable, one line at the top of the cart names what was removed. It clears when the cart is closed or the order is sent. Display only, nothing changes in the request.
- Delivery day check: the form now accepts the same days as the order function (tomorrow to 90 days ahead, by Jordan's date even if the phone is set to another country). A day too far ahead gets its own message with the last day and the kitchen's phone, instead of "pick tomorrow or later". Messages are always ours in Arabic, not the browser's.

## Ideas approved by the manager (do the first one next)
1. **The security desk task the owner approved on 2026-12-28.**
   - Why and how: the details are in the task list on the private office page, in its "how" field. This repo is public, so do not write them in this file or in a pull request.
   - If you cannot reach that page or the service, leave it and note here that it is still waiting.
   - 2026-12-29: still waiting. It is outside what this maintainer may change, so it needs the owner.
2. **When an item sells out while the customer is ordering, fix the cart in place instead of asking them to reload.**
   - Why: today the order is refused with "refresh the page and try again", the item stays in the cart, and a reload empties the name, phone, address, day and notes. The manager reproduced this with a mocked server. Asking again for what was just typed is a known form problem: https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html
   - How: only when the order function answers 409, read `menu_items` again with the same code that runs on page load (make it one function), so the sold-out item leaves the cart and the existing `gone` line names it. Keep every field as typed, show the new total, and say in `msg` that they can check the order and send again. Never resend by itself. If the menu cannot be read or nothing changed, keep today's message. If the cart ends up empty, show the normal empty cart. Do not save the customer's details on the device.
   - Check: one item sold out, two, the whole cart, the menu failing after the 409, a changed price at the same time (the new total must be visible before sending), and a normal order. 360 and desktop, no page errors, no sideways scroll.

## Ideas

## Needs a decision
- Order notifications: the saved order has both `email_status` and `whatsapp_status` as `not configured`, so the kitchen gets no alert for a new order and has to check the `orders` table. Which one should be set up, email or WhatsApp? It needs a secret in Supabase, so only the owner can do it.
