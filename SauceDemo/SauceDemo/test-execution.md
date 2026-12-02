# SauceDemo – Test Execution Report

## 1. Project Information

Application: https://www.saucedemo.com/
Testing Type: Manual Testing
Testing Approach: Functional, Exploratory and
Account-Based Testing
Test Environment: Web Browser

Planned Test Cases: 39

## 2. Standard User – Baseline Execution

Account: standard_user

| Module | Total | Passed | Failed |
|---|---:|---:|---:|
| Login | 5 | 5 | 0 |
| Product Inventory | 7 | 7 | 0 |
| Shopping Cart | 6 | 6 | 0 |
| Checkout | 6 | 6 | 0 |
| Logout | 1 | 1 | 0 |
| TOTAL | 25 | 25 | 0 |

Execution Status: COMPLETED

## 3. Standard User – Additional Observations

### TC_CART_001 – Reset App State
Cart was cleared after Reset App State.
However, the product button remained as Remove
instead of changing to Add to cart.

Further verification required.

### TC_CHECKOUT_006 – Order Confirmation
Order confirmation page appeared successfully.
The exact confirmation wording was not recorded.
Further wording verification may be performed.

### TC_CHECKOUT_002 – Validation Procedure
Expected validation message appeared.
Test steps reviewed and simplified.

## 4. Account-Based Testing

### TC_ACC_001 – locked_out_user

Expected Result:
Access denied with locked-out message.

Actual Result:
Expected error message displayed.

Status: PASS

Additional account tests are pending.

## 5. Exploratory Testing – error_user

Account: error_user

| Area | Observation | Follow-up |
|---|---|---|
| Product Details | Some product information appeared missing | Re-test |
| Name A-Z Sorting | Initial order already alphabetical; action not verified | Re-test |
| Name Z-A Sorting | Error message displayed | Re-test |
| Price Low-High | Intermittent sorting errors | Re-test |
| Price High-Low | Error message displayed | Re-test |
| Multiple Products | Bolt T-Shirt could not be added | Re-test |
| Remove from Inventory | Remove button did not work | Re-test |
| Verify Cart | Cart contents displayed | Observed |
| Remove from Cart | Removal worked | Observed |

Note:
These are exploratory observations for error_user.
They are not confirmed general application defects.

## 6. Execution Summary

Standard User:
25 executed
25 passed
0 failed

Additional Account-Based Testing:
1 executed
1 passed
7 pending

Other additional tests:
6 account-based / UI / state / functional
scenarios pending or requiring re-testing.

Overall Project Status: IN PROGRESS

## 7. Next Testing Session

1. Re-test Reset App State.
2. Continue problem_user testing.
3. Test performance_glitch_user.
4. Re-test error_user sorting and cart.
5. Test visual_user.
6. Execute remaining UI and additional functional cases.
