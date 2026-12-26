# Improvements

## Done
- Customer reviews: verified by order number and phone, picked 4 and 5 star comments shown as a selection (never as the full set), kitchen replies, direct link `#rate-<order>`. No public average, because only picked reviews are shown.

## Ideas approved by the manager (do the first one next)
1. **Order summary on the confirmation screen.**
   - Why: after sending, the customer sees only the order number and the total. The items and the delivery day are gone, so they cannot check for a mistake or take a useful screenshot. The site sends no email, so this screen is their only record. Baymard's advice is to always show an order summary and the expected date there: https://baymard.com/blog/order-confirmation-page
   - How: on success, before `cart={}`, keep the item names and quantities and the chosen day, then show them in `#done` under the number. Use `textContent`, or names from `M` only. Do not show or store the name, phone, address or notes. Word the day as the day asked for, not as confirmed, because the kitchen still confirms the time. Nothing changes in the request or in Supabase.
   - Check: a range-priced item (`e3`), a long order on a phone (the summary scrolls and "تمام" is reachable), a failed send (cart kept, no summary), and a second order (no leftovers from the first).

## Ideas

## Needs a decision
