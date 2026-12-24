# MarketNest QA: manual testing project

Manual testing of MarketNest, a small practice online shop with deliberate bugs. The shop was built with AI (Claude) for QA practice. Nothing is sold, sent or saved.

## Scope

Login, product sorting, cart, discount code, checkout, logout and mobile display, tested against 11 requirements (R1 to R11).

## Results of the first test round

| Test cases | Passed | Failed | Unique defects |
| --- | --- | --- | --- |
| 42 | 30 | 12 | 11 |

All defects are open. Retest and regression are still to be done.

## Defects (logged in Linear)

| ID | Test case | Defect | Severity |
| --- | --- | --- | --- |
| DML-7 | TC21 | Quantity -1 is accepted and gives a negative total | Critical |
| DML-8 | TC24 | SAVE10 can be applied twice | Critical |
| DML-2 | TC02 | Password in the wrong case is accepted | High |
| DML-6 | TC19 | Quantity 11 is accepted | High |
| DML-9 | TC31 | Order is accepted with an empty postal code | High |
| DML-10 | TC34 | Phone number with letters is accepted | High |
| DML-11 | TC35 | Short phone number is accepted | High |
| DML-12 | TC39 | Cart items remain after logging out | High |
| DML-3 | TC11, TC12 | "Price: high to low" sorts incorrectly | Medium |
| DML-5 | TC15 | Cart badge still shows 3 after removing every item | Medium |
| DML-13 | TC41 | Shop pages do not fit the phone screen | Medium |

## Environment and tools

- Windows 11 PC
- Linear for defect tracking
- Browser developer tools for phone-sized views

## How to run the shop

Download the repository and open `index.html` in a browser.

Test account: `tester` / `Test@123`. Refreshing the page resets everything.

## Files

- `index.html`: the application under test
- `docs/MarketNest-QA.pdf`: requirements, test plan, test cases, results and evidence
