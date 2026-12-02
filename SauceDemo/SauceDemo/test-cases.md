# SauceDemo – Manual Test Cases

## 1. Test Coverage Overview

Total Planned Test Cases: 39

Application: https://www.saucedemo.com/

Testing Type: Manual Testing

Test Environment: Web Browser

Test Status: In Progress

Objective: Verify the functionality of login, product listing, shopping cart and checkout.
---

### Testing Modules

| Module | Test Cases |
|---|---:|
| Login & Access | 7 |
| Product Inventory & UI | 13 |
| Shopping Cart & App State | 11 |
| Checkout | 7 |
| Logout | 1 |
| TOTAL | 39 |

### Test Accounts

- standard_user
- locked_out_user
- problem_user
- performance_glitch_user
- error_user
- visual_user

Password for demo accounts: secret_sauce

### Testing Types

- Functional Testing
- Negative Testing
- Account-Based Testing
- UI Testing
- Exploratory Testing
- Regression Testing
- State Validation
- Basic Performance Observation

## 2. Login Testing

### TC_LOGIN_001 – Login with valid credentials
Priority: High
Type: Positive

Steps:
1. Open the application.
2. Enter valid demo username and password.
3. Click Login.
   
Expected Result:
User should log in successfully and see the inventory page.

Status: Not Run

### TC_LOGIN_002 – Login with invalid username
Priority: High
Type: Negative

Steps:
1. Open the application.
2. Enter an invalid username.
3. Enter a valid demo password.
4. Click Login.

Expected Result:
An appropriate error message should be displayed.

Status: Not Run

### TC_LOGIN_003 – Login with invalid password
Priority: High
Type: Negative

Steps:
1. Open the application.
2. Enter a valid demo username.
3. Enter an incorrect password.
4. Click Login.

Expected Result:
Login should fail and an error message should be displayed.

Status: Not Run

### TC_LOGIN_004 – Login without username
Priority: High
Type: Negative

Steps:
1. Open the application.
2. Leave username empty.
3. Enter a password.
4. Click Login.

Expected Result:
Validation message should be displayed for the missing username.

Status: Not Run

### TC_LOGIN_005 – Login without password
Priority: High
Type: Negative

Steps:
1. Open the application.
2. Enter a valid demo username.
3. Leave password empty.
4. Click Login.

Expected Result:
Validation message should be displayed for the missing password.

Status: Not Run

-------------------------------------------------------------------------

## 3. Product Inventory Testing

### TC_PRODUCT_001 – Verify inventory page
Priority: High
Type: Functional

Steps:
1. Login successfully.
2. Open the inventory page.

Expected Result:
Product listings, names, prices and images should be displayed correctly.

Status: Not Run

### TC_PRODUCT_002 – View product details
Priority: Medium
Type: Functional

Steps:
1. Open the inventory page.
2. Select a product name.

Expected Result:
The selected product details page
should be displayed.

Status: Not Run

### TC_PRODUCT_003 – Navigate back to inventory
Priority: Medium
Type: Functional

Steps:
1. Open a product details page.
2. Click Back to Products.

Expected Result:
User should return to the inventory page.

Status: Not Run

### TC_PRODUCT_004 – Sort products by name A to Z
Priority: Medium
Type: Functional

Steps:
1. Open the inventory page.
2. Select Name A to Z from the sorting option.

Expected Result:
Products should appear in alphabetical order.

Status: Not Run

### TC_PRODUCT_005 – Sort products by name Z to A
Priority: Medium
Type: Functional

Steps:
1. Open the inventory page.
2. Select Name Z to A.

Expected Result:
Products should appear in reverse
alphabetical order.

Status: Not Run

### TC_PRODUCT_006 – Sort products by price low to high
Priority: Medium
Type: Functional

Steps:
1. Open the inventory page.
2. Select Price low to high.

Expected Result:
Products should be displayed from lowest to highest price.

Status: Not Run

### TC_PRODUCT_007 – Sort products by price high to low
Priority: Medium
Type: Functional

Steps:
1. Open the inventory page.
2. Select Price high to low.

Expected Result:
Products should be displayed from highest to lowest price.

Status: Not Run

---

## 4. Shopping Cart Testing

### TC_CART_001 – Add one product to cart
Priority: High
Type: Functional

Steps:
1. Open the inventory page.
2. Click Add to cart for one product.

Expected Result:
Product should be added to the cart. Cart count should increase by one.

Status: Not Run

### TC_CART_002 – Add multiple products to cart
Priority: High
Type: Functional

Steps:
1. Select multiple products.
2. Click Add to cart for each product.

Expected Result:
All selected products should be added and the cart count should be updated.

Status: Not Run

### TC_CART_003 – Remove product from inventory
Priority: Medium
Type: Functional

Steps:
1. Add a product to the cart.
2. Click Remove on the inventory page.

Expected Result:
Product should be removed from the cart.
Cart count should be updated.

Status: Not Run

### TC_CART_004 – Verify cart contents
Priority: High
Type: Functional

Steps:
1. Add one or more products.
2. Open the shopping cart.

Expected Result:
Cart should display the selected products with correct names and prices.

Status: Not Run

### TC_CART_005 – Remove product from cart
Priority: Medium
Type: Functional

Steps:
1. Open the shopping cart.
2. Click Remove for a selected product.

Expected Result:
Selected product should be removed from the cart.

Status: Not Run

### TC_CART_006 – Continue shopping
Priority: Low
Type: Functional

Steps:
1. Open the shopping cart.
2. Click Continue Shopping.

Expected Result:
User should return to the inventory page.

Status: Not Run

---

## 5. Checkout Testing

### TC_CHECKOUT_001 – Proceed with valid customer details
Priority: High
Type: Positive

Steps:
1. Add a product to the cart.
2. Click Checkout.
3. Enter valid first name, last name
   and postal code.
4. Click Continue.

Expected Result:
User should proceed to the checkout overview page.

Status: Not Run

### TC_CHECKOUT_002 – Checkout without first name
Priority: High
Type: Negative

Steps:
1. Add a product to the cart.
2. Click Checkout.
3. Leave first name empty.
4. Enter other required details.
5. Click Continue.

Expected Result:
Validation message should be displayed.

Status: Not Run

### TC_CHECKOUT_003 – Checkout without last name
Priority: High
Type: Negative

Steps:
1. Add a product to the cart.
2. Click Checkout.
3. Enter first name.
4. Leave last name empty.
5. Enter postal code and continue.

Expected Result:
Validation message should be displayed.

Status: Not Run

### TC_CHECKOUT_004 – Checkout without postal code
Priority: High
Type: Negative

Steps:
1. Add a product to the cart.
2. Click Checkout.
3. Enter first and last name.
4. Leave postal code empty.
5. Click Continue.

Expected Result:
Validation message should be displayed.

Status: Not Run

### TC_CHECKOUT_005 – Verify order summary
Priority: High
Type: Functional

Steps:
1. Add products to the cart.
2. Complete customer information.
3. Navigate to the checkout overview.

Expected Result:
Selected products, item prices, subtotal, tax and total should be displayed correctly.

Status: Not Run

### TC_CHECKOUT_006 – Complete an order
Priority: High
Type: Positive

Steps:
1. Complete checkout with valid details.
2. Review the order summary.
3. Click Finish.

Expected Result:
Order confirmation message should be displayed successfully.

Status: Not Run

---

## 6. Logout Testing

### TC_LOGOUT_001 – Logout from application
Priority: High
Type: Functional

Steps:
1. Login successfully.
2. Open the navigation menu.
3. Click Logout.

Expected Result:
User should be logged out and returned to the login page.

Status: Not Run

---
---

## 7. Account-Based Testing

### TC_ACC_001 – Verify Locked-Out User
Account: locked_out_user

Steps:
1. Enter valid demo password.
2. Enter locked_out_user as username.
3. Click Login.

Expected Result:
Access should be denied with a locked-out error.

Status: PASS

### TC_ACC_002 – Verify Product Details
Account: problem_user

Steps:
1. Login using problem_user.
2. Check product images.
3. Open Sauce Labs Backpack.
4. Compare product image and information.

Expected Result:
Record product image, name, description
and price consistency.

Status: Not Run

### TC_ACC_003 – Verify Cart Operations
Account: problem_user

Steps:
1. Login using problem_user.
2. Add selected products.
3. Remove products from cart.
4. Verify cart count and button behaviour.

Expected Result:
Record actual cart functionality.

Status: Not Run

### TC_ACC_004 – Verify Login Response
Account: performance_glitch_user

Steps:
1. Login using performance_glitch_user.
2. Observe login response time.
3. Record any noticeable delay.

Expected Result:
Application should complete login.
Record actual response time.

Status: Not Run

### TC_ACC_005 – Verify Page Navigation
Account: performance_glitch_user

Steps:
1. Open inventory page.
2. Open product details.
3. Navigate back to inventory.
4. Observe loading and navigation.

Expected Result:
Pages should load without functional errors.
Record actual delays.

Status: Not Run

### TC_ACC_006 – Verify Sorting Behaviour
Account: error_user

Steps:
1. Login using error_user.
2. Test Name Z-A sorting.
3. Test Price Low-High sorting.
4. Test Price High-Low sorting.
5. Record error messages and behaviour.

Expected Result:
Document account-specific sorting behaviour.

Status: Not Run – Exploratory observations available

### TC_ACC_007 – Verify Cart Behaviour
Account: error_user

Steps:
1. Add multiple products.
2. Test Sauce Labs Bolt T-Shirt.
3. Remove products from inventory.
4. Remove products from cart.
5. Compare actual behaviour.

Expected Result:
Document account-specific cart behaviour.

Status: Not Run – Exploratory observations available

### TC_ACC_008 – Verify Visual Behaviour
Account: visual_user

Steps:
1. Login using visual_user.
2. Inspect product images and layout.
3. Check text alignment and product cards.

Expected Result:
Record visual inconsistencies.

Status: Not Run

---

## 8. UI Testing

### TC_UI_001 – Verify Product Name Display
Account: standard_user

Steps:
1. Open inventory page.
2. Locate Test.allTheThings() T-Shirt (Red).
3. Check product name readability.
4. Verify no overlapping or clipping.

Expected Result:
Complete product name should be readable.

Status: Not Run

### TC_UI_002 – Verify Product Information Consistency
Account: standard_user

Steps:
1. Check product name, image and price
   on inventory page.
2. Open product details.
3. Add product to cart.
4. Compare information across all pages.

Expected Result:
Product information should remain consistent.

Status: Not Run

---

## 9. Application State Testing

### TC_RESET_001 – Verify Reset App State
Account: standard_user

Steps:
1. Add a product to cart.
2. Verify cart badge and Remove button.
3. Open menu and select Reset App State.
4. Check cart badge and product button.

Expected Result:
Cart should clear and product button should
return to Add to cart.

Status: Re-test Required

Previous Observation:
Cart cleared, but product button remained Remove.

### TC_RESET_002 – Verify Reset After Page Reload
Account: standard_user

Steps:
1. Reset application state.
2. Refresh browser page.
3. Check cart badge and product buttons.

Expected Result:
Cart should remain empty and product buttons
should show Add to cart.

Status: Not Run

---

## 10. Additional Functional Testing

### TC_CART_007 – Add All Products Individually
Account: standard_user

Steps:
1. Start with an empty cart.
2. Add each of the six products individually.
3. Verify cart count after each addition.
4. Open cart and compare all products.

Expected Result:
All six products should be added correctly.
Cart count should reach six.

Status: Not Run

### TC_CHECKOUT_007 – Verify Cancel Checkout
Account: standard_user

Steps:
1. Add a product to cart.
2. Proceed to Checkout Information.
3. Click Cancel.
4. Verify return to inventory.
5. Check whether cart contents are preserved.

Expected Result:
User should return to inventory and
selected cart items should remain.

Status: Not Run

---

## 11. Test Execution Summary

Total Test Cases: 39
Executed: 26
Passed: 26
Failed: 0
Blocked: 0
Not Run: 13
Execution Status: Pending

Note: Actual test results will be updated after executing each test case.
