# SauceDemo – Defect Log

## 1. Overview

This document records defects and unexpected behaviours observed during manual testing of the SauceDemo application.

- **Project:** SauceDemo
- **Testing type:** Manual testing
- **Environment:** SauceDemo web application
- **Defect IDs:** BUG-001 to BUG-015
- **Note:** Severity levels are proposed based on the observed impact and may be adjusted after retesting.

## 2. Defect Summary

| Defect ID | Description | Account | Proposed Severity |
|---|---|---|---|
| BUG-001 | Incorrect product images | problem_user | Medium |
| BUG-002 | Incorrect product details | problem_user | Medium |
| BUG-003 | Incorrect Add to Cart / Remove button behaviour | problem_user | High |
| BUG-004 | Noticeable login response delay | performance_glitch_user | Medium |
| BUG-005 | No loading feedback during login | performance_glitch_user | Low |
| BUG-006 | Slow navigation from cart to inventory | performance_glitch_user | Low |
| BUG-007 | Slow navigation from product details to inventory | performance_glitch_user | Low |
| BUG-008 | Incorrect product images | visual_user | Medium |
| BUG-009 | Product sorting malfunction | visual_user | Medium |
| BUG-010 | Incorrect image alignment in cart | visual_user | Low |
| BUG-011 | Product prices associated incorrectly | visual_user | High |
| BUG-012 | Checkout button alignment issue | Account to be confirmed | Low |
| BUG-013 | Inventory product button alignment issue | Account to be confirmed | Low |
| BUG-014 | Cart data persists across user sessions | standard_user | High |
| BUG-015 | Checkout possible with an empty cart | standard_user | High |

## 3. Detailed Defect Reports

### BUG-001: Incorrect Product Images

- **Related test case:** TC_ACC_002
- **Account:** problem_user
- **Severity:** Medium
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Log in using the problem_user account.
2. Open the inventory page.
3. Review the product images displayed.

**Expected result:**
Each product should display its correct image.

**Actual result:**
Product images were incorrect. The displayed images showed dogs instead of the expected product images.

---

### BUG-002: Incorrect Product Details

- **Related test case:** TC_ACC_002
- **Account:** problem_user
- **Severity:** Medium
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Log in using the problem_user account.
2. Open the inventory page.
3. Review the product information.
4. Open product details where applicable.

**Expected result:**
Product names, descriptions and other displayed details should correspond to the correct products.

**Actual result:**
Product details were incorrect or did not correspond to the expected product information.

---

### BUG-003: Incorrect Add to Cart / Remove Button Behaviour

- **Related test cases:** TC_ACC_002, TC_ACC_003
- **Account:** problem_user
- **Severity:** High
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Log in using the problem_user account.
2. Open the inventory page.
3. Review the product buttons.
4. Try adding products to the cart.

**Expected result:**
Products not in the cart should display an Add to cart button. After adding a product, the button should change to Remove.

**Actual result:**
Three products displayed Remove instead of Add to cart. The Sauce Labs Bolt T-Shirt could not be added to the cart.

**Note:** The cart-related test was marked as failed based on the observed button behaviour. Not every cart operation was independently verified.

---

### BUG-004: Noticeable Login Response Delay

- **Related test case:** TC_ACC_004
- **Account:** performance_glitch_user
- **Severity:** Medium
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Open the SauceDemo login page.
2. Enter valid credentials for performance_glitch_user.
3. Click Login.
4. Observe the response.

**Expected result:**
The application should respond within a reasonable time after the Login button is clicked.

**Actual result:**
A noticeable delay occurred after clicking Login. The delay was long enough to make it appear that the click had not registered.

---

### BUG-005: No Loading Feedback During Login

- **Related test case:** TC_ACC_004
- **Account:** performance_glitch_user
- **Severity:** Low
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Open the SauceDemo login page.
2. Enter valid credentials for performance_glitch_user.
3. Click Login.
4. Observe the page while waiting for the login response.

**Expected result:**
The application should provide visible feedback, such as a loading indicator, while processing the login request.

**Actual result:**
No loading indicator or progress feedback was displayed. The screen appeared frozen during the delay.

---

### BUG-006: Slow Navigation from Cart to Inventory

- **Related test case:** TC_ACC_005
- **Account:** performance_glitch_user
- **Severity:** Low
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Log in using performance_glitch_user.
2. Open the shopping cart.
3. Navigate back to the inventory page.
4. Observe the response time.

**Expected result:**
The inventory page should load within a reasonable time.

**Actual result:**
Noticeable delay occurred when navigating from the cart to the inventory page.

---

### BUG-007: Slow Navigation from Product Details to Inventory

- **Related test case:** TC_ACC_005
- **Account:** performance_glitch_user
- **Severity:** Low
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Log in using performance_glitch_user.
2. Open a product details page.
3. Navigate back to the inventory page.
4. Observe the response time.

**Expected result:**
The inventory page should load within a reasonable time.

**Actual result:**
Noticeable delay occurred when returning from the product details page to the inventory page.

---

### BUG-008: Incorrect Product Images

- **Related test case:** TC_ACC_008
- **Account:** visual_user
- **Severity:** Medium
- **Status:** Observed – possible duplicate of BUG-001

**Steps to reproduce:**
1. Log in using visual_user.
2. Open the inventory page.
3. Review the product images.
4. Compare the images with the corresponding product names.

**Expected result:**
Each product should display its correct image.

**Actual result:**
Incorrect product images were displayed.

**Note:** This observation may be related to BUG-001. Keep both entries until the behaviour has been compared and confirmed.

---

### BUG-009: Product Sorting Malfunction

- **Related test case:** TC_ACC_008
- **Account:** visual_user
- **Severity:** Medium
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Log in using visual_user.
2. Open the inventory page.
3. Use the product sorting options.
4. Observe the product order after selecting a sorting option.

**Expected result:**
Products should be sorted according to the selected option.

**Actual result:**
Sorting did not work as expected.

---

### BUG-010: Incorrect Image Alignment in Shopping Cart

- **Related test case:** TC_ACC_008
- **Account:** visual_user
- **Severity:** Low
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Log in using visual_user.
2. Add products to the shopping cart.
3. Open the cart page.
4. Review the alignment of product images.

**Expected result:**
Product images should be displayed consistently and aligned correctly with their corresponding product information.

**Actual result:**
Product image alignment in the cart was incorrect.

---

### BUG-011: Incorrect Product-Price Association

- **Related test case:** TC_ACC_008
- **Account:** visual_user
- **Severity:** High
- **Status:** Observed – requires retesting

**Steps to reproduce:**
1. Log in using visual_user.
2. Open the inventory page.
3. Review product names and prices.
4. Compare the displayed prices with their corresponding products.

**Expected result:**
Each product should display its correct price.

**Actual result:**
Product prices were not correctly associated with the corresponding products.

---

### BUG-012: Checkout Button Alignment Issue

- **Related test case:** Visual observation
- **Account:** To be confirmed
- **Severity:** Low
- **Status:** Observed – account and reproduction details to be confirmed

**Steps to reproduce:**
1. Navigate to the shopping cart.
2. Review the checkout button.
3. Observe its position and alignment.

**Expected result:**
The checkout button should be positioned and aligned consistently with the page layout.

**Actual result:**
The checkout button alignment was incorrect.

---

### BUG-013: Inventory Product Button Alignment Issue

- **Related test case:** Visual observation
- **Account:** To be confirmed
- **Severity:** Low
- **Status:** Observed – account and reproduction details to be confirmed

**Steps to reproduce:**
1. Open the inventory page.
2. Review the Add to cart / Remove buttons.
3. Compare their alignment across the product listings.

**Expected result:**
Product buttons should be consistently aligned within the inventory layout.

**Actual result:**
Product button alignment was incorrect.

---

### BUG-014: Cart Data Persists Across User Sessions

- **Related test case:** Additional observation
- **Account:** Observed after switching from visual_user to standard_user
- **Severity:** High
- **Status:** Observed – requires independent reproduction

**Steps to reproduce:**
1. Log in using visual_user.
2. Add one or more products to the shopping cart.
3. Use the application's Logout option.
4. Log in using standard_user.
5. Open the shopping cart.

**Expected result:**
The new user's cart should be separate from the previous user's cart. Products added by visual_user should not appear in standard_user's cart.

**Actual result:**
Products added during the visual_user session were still visible after logging out and logging in as standard_user.

**Impact:**
This may indicate that cart data is not being properly isolated between user sessions.

---

### BUG-015: Checkout Possible with an Empty Cart

- **Related test case:** Additional observation
- **Account:** standard_user
- **Severity:** High
- **Status:** Observed – requires independent reproduction

**Steps to reproduce:**
1. Log in using standard_user.
2. Open the shopping cart.
3. Ensure the cart contains no products.
4. Observe the checkout button.
5. Click Checkout and observe the application response.

**Expected result:**
The application should prevent checkout when the cart is empty.

**Actual result:**
The checkout button was enabled even when the cart contained no products, and it was possible to proceed to checkout.

**Impact:**
Users may be able to proceed through the checkout flow without selecting any products.

## 4. Testing Notes

- Defects were identified through manual testing using different SauceDemo test accounts.
- Some observations require retesting to confirm consistency.
- BUG-001 and BUG-008 may describe the same underlying image issue.
- BUG-012 and BUG-013 need account details confirmed.
- BUG-014 and BUG-015 should be independently reproduced before treating their severity as final.
- No defect should be considered fixed until it has been retested successfully.

## 5. Conclusion

Manual testing identified functional, usability, performance and visual issues across several SauceDemo test accounts.

The defects are documented with their observed behaviour and proposed severity. Further retesting is recommended to confirm reproducibility, investigate possible duplicate defects and verify any fixes.
