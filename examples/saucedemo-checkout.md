# SauceDemo checkout

Generate a manual test suite for [SauceDemo](https://www.saucedemo.com/), a public practice storefront with a simulated checkout. Copy the text inside the block into your ZEST FREE message, replacing the feature placeholder. Run each generated scenario in the demo site using the supplied test data.

```text
Title: Complete a Swag Labs checkout

Description:
As a signed-in shopper, I want to add a product to my cart, enter my checkout details, and review the total before completing the order so I can verify what I’m buying and see confirmation.

Test setup:
- Site: https://www.saucedemo.com/
- Public demo username: standard_user
- Public demo password: secret_sauce
- Start each scenario with an empty cart unless it specifies another starting state.
- Product: Sauce Labs Backpack.
- Valid checkout details: First Name = Test, Last Name = User, Zip/Postal Code = 12345.
- Use only the demo account and fictional checkout details. The order is simulated.

Navigation:
1. At Login, enter the demo credentials and select Login to open Products.
2. On Products, select Add to cart for Sauce Labs Backpack, then open the cart icon to reach Your Cart.
3. On Your Cart, select Checkout to open Checkout: Your Information.
4. Enter First Name, Last Name, and Zip/Postal Code, then select Continue to open Checkout: Overview.
5. On Checkout: Overview, select Finish to open Checkout: Complete!, then select Back Home to return to Products.

Acceptance criteria:
AC1. Adding one Sauce Labs Backpack from Products updates the cart count to 1. Your Cart lists the backpack with quantity 1 and a unit price of $29.99.
AC2. With exactly one checkout field blank and the other two filled, selecting Continue keeps the shopper on Checkout: Your Information. The error is “First Name is required”, “Last Name is required”, or “Postal Code is required”, matching the blank field. Test each field independently.
AC3. With all three fields filled, selecting Continue opens Checkout: Overview. With one Sauce Labs Backpack, the item total is $29.99, tax is $2.40, and the final total is $32.39.
AC4. Selecting Cancel on Checkout: Your Information returns the shopper to Your Cart with the backpack still present at quantity 1.
AC5. Selecting Finish on Checkout: Overview opens Checkout: Complete! and displays “Thank you for your order!”. Selecting Back Home returns the shopper to Products with an empty cart.
```
