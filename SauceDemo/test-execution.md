# SauceDemo – Test Execution Report

## 1. Project Overview

**Application:** SauceDemo  
**Testing Type:** Manual Software Testing  
**Testing Approach:** Functional, Negative, Exploratory, UI and Account-Based Testing  
**Test Environment:** Web Browser  
**Total Planned Test Cases:** 39  
**Project Status:** Execution Completed – Defect Documentation in Progress

## 2. Overall Test Execution Summary

| Module | Planned | Passed | Failed | Re-test | Not Run |
|---|---:|---:|---:|---:|---:|
| Login & Access | 7 | 6 | 1 | 0 | 0 |
| Product Inventory & UI | 13 | 9 | 3 | 1 | 0 |
| Shopping Cart & App State | 11 | 8 | 1 | 2 | 0 |
| Checkout | 7 | 7 | 0 | 0 | 0 |
| Logout | 1 | 1 | 0 | 0 | 0 |
| **TOTAL** | **39** | **31** | **5** | **3** | **0** |

## 3. Detailed Test Execution Register

| Test ID | Test Scenario | Test Account | Status |
|---|---|---|---|
| TC_LOGIN_001 | Login with valid credentials | standard_user | PASS |
| TC_LOGIN_002 | Login with invalid username | standard_user | PASS |
| TC_LOGIN_003 | Login with invalid password | standard_user | PASS |
| TC_LOGIN_004 | Login without username | standard_user | PASS |
| TC_LOGIN_005 | Login without password | standard_user | PASS |
| TC_PRODUCT_001 | Verify inventory page | standard_user | PASS |
| TC_PRODUCT_002 | View product details | standard_user | PASS |
| TC_PRODUCT_003 | Navigate back to inventory | standard_user | PASS |
| TC_PRODUCT_004 | Sort Name A–Z | standard_user | PASS |
| TC_PRODUCT_005 | Sort Name Z–A | standard_user | PASS |
| TC_PRODUCT_006 | Sort Price Low–High | standard_user | PASS |
| TC_PRODUCT_007 | Sort Price High–Low | standard_user | PASS |
| TC_CART_001 | Add one product | standard_user | PASS |
| TC_CART_002 | Add multiple products | standard_user | PASS |
| TC_CART_003 | Remove product from inventory | standard_user | PASS |
| TC_CART_004 | Verify cart contents | standard_user | PASS |
| TC_CART_005 | Remove product from cart | standard_user | PASS |
| TC_CART_006 | Continue shopping | standard_user | PASS |
| TC_CHECKOUT_001 | Proceed with valid details | standard_user | PASS |
| TC_CHECKOUT_002 | Checkout without first name | standard_user | PASS |
| TC_CHECKOUT_003 | Checkout without last name | standard_user | PASS |
| TC_CHECKOUT_004 | Checkout without postal code | standard_user | PASS |
| TC_CHECKOUT_005 | Verify order summary | standard_user | PASS |
| TC_CHECKOUT_006 | Complete an order | standard_user | PASS |
| TC_LOGOUT_001 | Logout from application | standard_user | PASS |
| TC_ACC_001 | Verify locked-out user | locked_out_user | PASS |
| TC_ACC_002 | Verify product details and images | problem_user | FAIL |
| TC_ACC_003 | Verify cart operations | problem_user | FAIL |
| TC_ACC_004 | Verify login response time | performance_glitch_user | FAIL |
| TC_ACC_005 | Verify page navigation | performance_glitch_user | FAIL |
| TC_ACC_006 | Verify sorting behaviour | error_user | RE-TEST |
| TC_ACC_007 | Verify cart behaviour | error_user | RE-TEST |
| TC_ACC_008 | Verify visual behaviour | visual_user | FAIL |
| TC_UI_001 | Verify product name display | standard_user | PASS |
| TC_UI_002 | Verify product information consistency | standard_user | PASS |
| TC_RESET_001 | Verify Reset App State | standard_user | RE-TEST |
| TC_RESET_002 | Verify reset after page reload | standard_user | PASS |
| TC_CART_007 | Add all six products individually | standard_user | PASS |
| TC_CHECKOUT_007 | Verify Cancel Checkout | standard_user | PASS |

## 4. Additional Testing Observations

### A. problem_user – Product and Cart Testing

**Test Cases:** TC_ACC_002, TC_ACC_003

Actual observations:

- Multiple product images displayed incorrect dog images.
- Product details were incorrect.
- Three products displayed Remove instead of Add to cart.
- Add/remove button behaviour did not work as expected.

**Result:** FAIL

### B. performance_glitch_user – Performance Testing

**Test Cases:** TC_ACC_004, TC_ACC_005

Actual observations:

- Login experienced noticeable delay.
- No loading indicator or progress feedback was displayed during login.
- The screen appeared frozen during the delay.
- Returning from cart to inventory experienced noticeable delay.
- Returning from product details to inventory also experienced noticeable delay.

**Result:** FAIL

### C. visual_user – Visual Testing

**Test Case:** TC_ACC_008

Actual observations:

- Product images did not match expected products.
- Product sorting did not work as expected.
- Cart product images were incorrectly aligned.
- Product prices appeared associated with incorrect products.

**Result:** FAIL

### D. standard_user – UI and Functional Testing

**Test Cases:** TC_UI_001, TC_UI_002

Actual observations:

- Product names displayed correctly.
- Product names were consistent between inventory and product details.
- Product descriptions and information were correct.
- Sorting worked correctly.
- Add to cart and Remove buttons worked correctly.
- Navigation between cart and inventory worked correctly.
- Checkout functionality worked.

**Result:** PASS

### E. Reset App State Observation

**Test Case:** TC_RESET_001

Actual observation:

- Shopping cart was cleared.
- Product button remained as Remove instead of changing back to Add to cart.

**Result:** RE-TEST

### F. Checkout Observation

**Test Case:** TC_CHECKOUT_006

Actual result:

- Order confirmation page appeared successfully.
- Confirmation wording differed from the example in the test procedure.

**Result:** PASS

## 5. Additional Application-Level Defects

The following observations were identified outside the original test scenarios and will be documented separately in `defect-log.md`.

| Defect ID | Description | Account |
|---|---|---|
| BUG-001 | Incorrect product images | problem_user |
| BUG-002 | Incorrect product details | problem_user |
| BUG-003 | Incorrect Add to cart / Remove button behaviour | problem_user |
| BUG-004 | Noticeable login response delay | performance_glitch_user |
| BUG-005 | Missing loading feedback during login | performance_glitch_user |
| BUG-006 | Delay navigating from cart to inventory | performance_glitch_user |
| BUG-007 | Delay navigating from product details to inventory | performance_glitch_user |
| BUG-008 | Incorrect product images | visual_user |
| BUG-009 | Product sorting malfunction | visual_user |
| BUG-010 | Incorrect cart image alignment | visual_user |
| BUG-011 | Incorrect product-price association | visual_user |
| BUG-012 | Checkout button alignment issue | To be confirmed |
| BUG-013 | Inventory product button alignment issue | To be confirmed |
| BUG-014 | Cart data persists between different user sessions | visual_user / standard_user |
| BUG-015 | Checkout possible with an empty cart | standard_user |

**Note:** Duplicate or related observations will be reviewed and consolidated in the defect log. Severity and root cause will be finalised after further verification.

## 6. Testing Progress and Conclusion

- Total planned test cases: 39
- Passed: 31
- Failed: 5
- Re-test required: 3
- Not run: 0

Testing covered functional workflows, negative scenarios, exploratory testing, account-specific behaviour, UI consistency and performance observations.

The standard user account demonstrated expected behaviour across the tested functional scenarios. Special test accounts exposed several application-specific issues, including product display problems, navigation delays and visual inconsistencies.

Additional application-level issues were identified concerning cart data persistence across user sessions and checkout availability with an empty cart.

**Final Deliverables:**
1. Test Plan
2. Test Cases
3. Test Execution Report
4. Defect Log
5. Supporting Test Evidence

**Project Status:** Test execution completed. Defect documentation and evidence organisation in progress.
