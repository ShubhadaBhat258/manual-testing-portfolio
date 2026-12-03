# SauceDemo – Test Execution Report

## 1. Project Overview

**Application:** SauceDemo  
**Testing Type:** Manual Software Testing  
**Testing Approach:** Functional, Negative, Exploratory, UI and Account-Based Testing  
**Test Environment:** Web Browser  
**Total Planned Test Cases:** 39  
**Project Status:** In Progress

## 2. Overall Test Execution Summary

| Module | Planned | Passed | Failed | Re-test | Not Run |
|---|---:|---:|---:|---:|---:|
| Login & Access | 7 | 6 | 0 | 0 | 1 |
| Product Inventory & UI | 13 | 7 | 0 | 1 | 5 |
| Shopping Cart & App State | 11 | 6 | 0 | 2 | 3 |
| Checkout | 7 | 6 | 0 | 0 | 1 |
| Logout | 1 | 1 | 0 | 0 | 0 |
| **TOTAL** | **39** | **26** | **0** | **3** | **10** |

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
| TC_ACC_002 | Verify product details and images | problem_user | NOT RUN |
| TC_ACC_003 | Verify cart operations | problem_user | NOT RUN |
| TC_ACC_004 | Verify login response time | performance_glitch_user | NOT RUN |
| TC_ACC_005 | Verify page navigation | performance_glitch_user | NOT RUN |
| TC_ACC_006 | Verify sorting behaviour | error_user | RE-TEST |
| TC_ACC_007 | Verify cart behaviour | error_user | RE-TEST |
| TC_ACC_008 | Verify visual behaviour | visual_user | NOT RUN |
| TC_UI_001 | Verify product name display | standard_user | NOT RUN |
| TC_UI_002 | Verify product information consistency | standard_user | NOT RUN |
| TC_RESET_001 | Verify Reset App State | standard_user | RE-TEST |
| TC_RESET_002 | Verify reset after page reload | standard_user | NOT RUN |
| TC_CART_007 | Add all six products individually | standard_user | NOT RUN |
| TC_CHECKOUT_007 | Verify Cancel Checkout | standard_user | NOT RUN |

## 4. Additional Testing Observations

### A. error_user – Exploratory Testing

The following behaviours were observed during exploratory testing:

- Product details appeared to be missing in some instances.
- Z–A sorting produced an error message.
- Price sorting showed intermittent errors.
- Sauce Labs Bolt T-Shirt could not be added to the cart.
- Remove button did not work from the inventory page.
- Product removal worked from the shopping cart page.

These observations require further verification and are not classified as general application defects.

### B. standard_user – Application State Observation

**TC_RESET_001 – Reset App State**

Actual observation:
- Shopping cart was cleared.
- Product button remained as Remove instead of changing back to Add to cart.

Status: RE-TEST

### C. Checkout Observation

**TC_CHECKOUT_006 – Complete an Order**

Actual result:
- Order confirmation page appeared successfully.
- Confirmation wording differed from the example in the test procedure.

Status: PASS

## 5. Testing Progress

- Original functional test cases: 25 completed.
- Additional account-based and UI testing: In progress.
- Total planned test cases: 39.
- Confirmed passed: 26.
- Re-test required: 3.
- Not executed: 10.

## 6. Next Testing Activities

1. Verify product behaviour using problem_user.
2. Test performance_glitch_user.
3. Re-test sorting and cart behaviour using error_user.
4. Test visual behaviour using visual_user.
5. Complete UI and application-state testing.
6. Execute the remaining additional functional test cases.
7. Document verified defects with screenshots and reproduction steps.

**Final Deliverable:** Consolidated test execution report, test cases and defect documentation.
