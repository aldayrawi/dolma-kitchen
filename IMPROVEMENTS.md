# Improvements

## Done
- Customer reviews: verified by order number and phone, picked 4 and 5 star comments shown as a selection (never as the full set), kitchen replies, direct link `#rate-<order>`. No public average, because only picked reviews are shown.
- Order summary on the confirmation screen: the day asked for, the items with quantities, then the total. It is taken from the request that was sent, and shows no name, phone, address or notes. A long order opens at the top.

## Ideas approved by the manager (do the first one next)
1. **Tell the customer when a sold-out item leaves the cart.**
   - Why: the cart is saved on the phone. When the customer comes back and an item has been marked unavailable, the page removes it without a word, so the total changes and they may send an order that is missing a dish. Checked with a mocked menu: the item disappears and nothing is said. Shopify also treats this as something to report, with an "already sold out" cart warning: https://shopify.dev/docs/storefronts/headless/building-with-the-storefront-api/cart/cart-warnings
   - How: where the `menu_items` answer does `delete cart[x.id]`, remember the names of the items that were really in the cart, and show one line at the top of the cart, for example "مش متوفر هسه وانشال من طلبك: شيشبرك". Use `textContent`, or names from `M` only. Clear it after the customer sends the order or closes the cart. Display only: no suggested replacement, no price or offer, and nothing changes in the request or in Supabase.
   - Check: a saved cart with one sold-out item, with two, and with only sold-out items (the line still shows above the empty cart message); a sold-out item that was not in the cart (no line); the menu request failing (no line); the order sent holds only what is left. 360 and 1280 wide, no sideways scroll.

## Ideas

## Needs a decision
