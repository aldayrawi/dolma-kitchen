# Improvements

## Done
- Customer reviews: verified by order number and phone, picked 4 and 5 star comments shown as a selection (never as the full set), kitchen replies, direct link `#rate-<order>`. No public average, because only picked reviews are shown.
- Order summary on the confirmation screen: the day asked for, the items with quantities, then the total. It is taken from the request that was sent, and shows no name, phone, address or notes. A long order opens at the top.
- Sold-out notice in the cart: when an item saved in the cart is marked unavailable, one line at the top of the cart names what was removed. It clears when the cart is closed or the order is sent. Display only, nothing changes in the request.

## Ideas approved by the manager (do the first one next)
1. **The security desk task the owner approved on 2026-12-28.**
   - Why and how: the details are in the task list on the private office page, in its "how" field. This repo is public, so do not write them in this file or in a pull request.
   - If you cannot reach that page or the service, leave it and note here that it is still waiting.

## Ideas

## Needs a decision
- Order notifications: the saved order has both `email_status` and `whatsapp_status` as `not configured`, so the kitchen gets no alert for a new order and has to check the `orders` table. Which one should be set up, email or WhatsApp? It needs a secret in Supabase, so only the owner can do it.
