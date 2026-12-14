# SauceDemo – Manual Software Testing Test Plan

## 1. Project Overview

This project focuses on manual testing of the
SauceDemo e-commerce web application.

Application: https://www.saucedemo.com/

Testing Type: Manual Software Testing

Testing Approach: Functional, Negative, Exploratory,
Account-Based, UI and Application State Testing.

Project Objective:
To verify application functionality, identify
unexpected behaviour, validate data accuracy
and evaluate the overall user experience.

Total Planned Test Cases: 39

---

## 2. Test Objectives

- Verify the main application functionalities.
- Validate login and logout functionality.
- Verify product listing, details and sorting.
- Test shopping cart and checkout workflows.
- Validate mandatory field inputs and error messages.
- Identify inconsistencies in product information.
- Evaluate application behaviour across different
  demo user accounts.
- Verify UI consistency and application state.
- Document and report reproducible defects.
- Prepare test execution and summary reports.

---

## 3. Scope of Testing

### 3.1 In Scope

- Login and Logout
- Product Inventory and Product Details
- Product Sorting
- Shopping Cart Operations
- Checkout Process
- Input Validation
- Account-Based Testing
- UI Testing
- Application State Validation
- Basic Performance Observation

### 3.2 Out of Scope

- Performance and load testing
- Security penetration testing
- Backend API testing
- Real payment gateway integration
- Database-level testing

---

## 3.3 Test Coverage and Distribution

The project includes 39 planned test cases.

| Testing Module | Test Cases |
|---|---:|
| Login & Access | 7 |
| Product Inventory & UI | 13 |
| Shopping Cart & App State | 11 |
| Checkout | 7 |
| Logout | 1 |
| TOTAL | 39 |

---

## 3.4 Test Accounts

The following demo accounts will be used to
verify different application behaviours.

1. standard_user
2. locked_out_user
3. problem_user
4. performance_glitch_user
5. error_user
6. visual_user

Demo password: secret_sauce

Purpose:
- standard_user: Normal functional testing.
- locked_out_user: Login restriction testing.
- problem_user: Product and cart behaviour testing.
- performance_glitch_user: Response time observations.
- error_user: Sorting and cart behaviour testing.
- visual_user: UI and visual consistency testing.

---

## 4. Testing Types

The following testing approaches will be used:

- Functional Testing
- Negative Testing
- Account-Based Testing
- Exploratory Testing
- UI Testing
- Regression Testing
- Application State Validation
- Basic Performance Observation
- Data Verification

---

## 5. Test Approach

Testing will be performed manually using
defined test scenarios and test cases.

### 5.1 Functional Testing

Each application feature will be tested against
its expected functionality.

### 5.2 Account-Based Testing

Multiple demo accounts will be used to identify
differences in application behaviour.

standard_user will be used as the baseline for
normal functional testing.

Special accounts will be used to explore
login restrictions, product inconsistencies,
cart behaviour and visual issues.

### 5.3 UI and Data Validation

Product names, images, descriptions and prices
will be checked across different application pages.

Product sorting, button behaviour and
application state will also be verified.

### 5.4 Defect Reporting

Unexpected and reproducible behaviour will be
documented with:

- Defect ID
- Test Case ID
- Test account
- Steps to reproduce
- Expected result
- Actual result
- Severity and priority
- Screenshot or supporting evidence

Account-specific demo behaviour will be
distinguished from general application defects.

### 5.5 Test Result Classification

Each test execution will be recorded using:

- PASS – Actual result matches expected result.
- FAIL – Actual result does not match expected result.
- RE-TEST – Additional verification is required.
- NOT RUN – Test has not yet been executed.

---

## 6. Test Environment

- Application: SauceDemo
- Application URL: https://www.saucedemo.com/
- Testing Type: Manual Testing
- Browser: To be recorded during execution.
- Operating System: To be recorded during execution.
- Test Accounts: Six SauceDemo demo accounts.
- Test Data: Demo customer information.

Testing evidence and execution results
will be maintained in GitHub.

---

## 7. Test Tools

- GitHub – Test documentation and version control.
- Web Browser – Application testing.
- Microsoft Excel – Test data and result tracking.
- Screenshots – Supporting test evidence.
- Azure DevOps / JIRA – Reference for test management
  and defect reporting practices.

---

## 8. Test Deliverables

The following deliverables will be maintained:

- Test Plan
- Test Cases
- Consolidated Test Execution Report
- Account-Based Testing Results
- UI Testing Results
- Defect Reports
- Screenshots and Supporting Evidence
- Final Test Summary Report

---

## 9. Entry Criteria

Testing can begin when:

- The application is accessible.
- Test accounts are available.
- Test scenarios and test cases are prepared.
- Required test data is available.
- Browser and test environment are ready.

---

## 10. Exit Criteria

Testing will be considered complete when:

- All planned test cases have been executed.
- Actual results have been documented.
- Failed and unexpected scenarios have been reviewed.
- Re-test activities have been completed where possible.
- Verified defects have been documented.
- Test execution and summary reports are prepared.

---

## 11. Project Status

Total Planned Test Cases: 39

Standard User Testing: 25 completed.

Additional Account-Based Testing:
completed

UI and Application State Testing:
Completed

Test Execution Report:Completed

Defect Documentation: Created, retest pending

Final Test Summary: Completed

Overall Project Status: Completed ; Retest once bugs are fixed

---

## 12. Project Repository

GitHub Repository:
https://github.com/ShubhadaBhat258/manual-testing-portfolio

Project Folder:
SauceDemo
