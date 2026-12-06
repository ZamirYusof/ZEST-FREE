# Fictional guest checkout

Copy the text inside the block into the generator prompt, replacing the placeholder.

```text
Title: Complete guest checkout

Description:
A guest shopper with an item in their cart can review delivery costs and pay by card without creating an account.

AC1. A guest with a non-empty cart can open checkout without signing in. An email address, street address, city, and postal code are required to place an order. For each blank required field, show an error next to that field and do not create an order.

AC2. Standard shipping costs RM5.00 when the merchandise subtotal is below RM100.00 and RM0.00 when it is RM100.00 or higher. Display the merchandise subtotal, shipping charge, and their sum before payment. The checkout uses two decimal places and has no other charges.

AC3. When a card payment is approved, create one order and show a confirmation with its order number. When a card payment is declined, show a payment error, keep the cart and delivery details, and do not create an order. The guest may retry with a different card.
```
