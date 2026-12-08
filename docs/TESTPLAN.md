# Student account test plan

## Purpose and execution

Use this plan to validate the current COBOL behavior with business stakeholders
and to guide future Node.js unit and integration tests. Each case is
independent: start a **new process** unless its preconditions say otherwise.
The application has one in-memory balance, initially 1000.00; it does not
identify individual students or retain balances between runs.

Run the COBOL programs together, for example from the repository root:

```sh
cobc -x -free -o account-system src/cobol/main.cob src/cobol/operations.cob src/cobol/data.cob
./account-system
```

Menu selections and amounts in the steps are entered on separate lines.
Balances are shown with six integer digits and two decimal digits. Record the
observed result, set status to Pass or Fail, and capture stakeholder decisions
in Comments. A blank status means not yet executed.

Cases marked **characterization** describe current implementation behavior, not
an endorsement of that behavior as a business rule. The input and overflow
examples were observed with GnuCOBOL in free-format mode; confirm them in the
target COBOL environment before using them as a migration compatibility
requirement. Stakeholders should explicitly decide whether the Node.js app
should preserve or change them.

## End-to-end business and menu cases

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status (Pass/Fail) | Comments |
|---|---|---|---|---|---|---|---|
| ACC-001 | Show menu and initial balance | New process | Select `1`. | The menu offers View Balance, Credit Account, Debit Account and Exit; `Current balance: 001000.00` is displayed, then the menu returns. | — | — | |
| ACC-002 | Repeated balance inquiry does not change the balance | New process | Select `1`, then `1` again. | Both inquiries display `001000.00`; the menu returns after each. | — | — | |
| ACC-003 | Credit an account | New process | Select `2`; enter `500`; select `1`. | Credit confirmation shows `001500.00`; the subsequent inquiry also shows `001500.00`. | — | — | |
| ACC-004 | Credit with cents | New process | Select `2`; enter `0.99`; select `1`. | Credit confirmation and inquiry show `001000.99`. | — | — | |
| ACC-005 | Credit zero | New process | Select `2`; enter `0`; select `1`. | The credit is accepted and confirmation and inquiry show `001000.00`. | — | — | Confirm whether zero-value transactions should be allowed. |
| ACC-006 | Debit with sufficient funds | New process | Select `3`; enter `300`; select `1`. | Debit confirmation and inquiry show `000700.00`. | — | — | |
| ACC-007 | Debit with cents | New process | Select `3`; enter `0.01`; select `1`. | Debit confirmation and inquiry show `000999.99`. | — | — | |
| ACC-008 | Debit exactly the available balance | New process | Select `3`; enter `1000`; select `1`. | Debit succeeds and confirmation and inquiry show `000000.00`. | — | — | Equality is permitted. |
| ACC-009 | Reject a debit just above the balance | New process | Select `3`; enter `1000.01`; select `1`. | `Insufficient funds for this debit.` is displayed; inquiry still shows `001000.00`. | — | — | No balance write should occur. |
| ACC-010 | Debit zero | New process | Select `3`; enter `0`; select `1`. | The debit is accepted and confirmation and inquiry show `001000.00`. | — | — | Confirm whether zero-value transactions should be allowed. |
| ACC-011 | Reject a positive debit from a zero balance | New process | Select `3`; enter `1000`; select `3`; enter `0.01`; select `1`. | The first debit leaves `000000.00`; the second displays the insufficient-funds message; inquiry remains `000000.00`. | — | — | |
| ACC-012 | Apply successive credits and debits to the latest balance | New process | Select `2`, enter `500`; select `3`, enter `300`; select `2`, enter `25`; select `1`. | Confirmations show `001500.00`, `001200.00`, and `001225.00`, respectively; inquiry shows `001225.00`. | — | — | Exercises read/write state across calls. |
| ACC-013 | Continue after insufficient funds | New process | Select `3`, enter `1500`; select `2`, enter `500`; select `3`, enter `1500`; select `1`. | First debit is rejected; credit shows `001500.00`; second debit succeeds and inquiry shows `000000.00`. | — | — | |
| ACC-014 | Handle unsupported numeric menu choices | New process | Select `0`, then `5`, then `1`. | Each unsupported choice displays `Invalid choice, please select 1-4.` and returns to the menu; inquiry shows `001000.00`. | — | — | The menu field is one digit; this case does not assert handling of arbitrary text or multi-digit input. |
| ACC-015 | Exit the application | New process | Select `4`. | `Exiting the program. Goodbye!` is displayed and the process terminates without another menu. | — | — | |
| ACC-016 | Balance is not retained between processes | New process | Select `2`, enter `500`; select `4`. Start a new process and select `1`. | First run confirms `001500.00`; the new process displays the initial `001000.00`. | — | — | Confirm the intended persistence requirement for the Node.js app. |

## Boundaries and characterization

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status (Pass/Fail) | Comments |
|---|---|---|---|---|---|---|---|
| ACC-017 | Reach the maximum representable balance | New process | Select `2`, enter `998999.9`; select `2`, enter `0.09`; select `1`. | Confirmations show `999999.90` and `999999.99`; inquiry shows `999999.99`. | — | — | Balance is unsigned `PIC 9(6)V99`. |
| ACC-018 | Characterization: credit beyond maximum balance | New process | Select `2`; enter `999000`; select `1`. | GnuCOBOL displays a successful credit and `000000.00`; inquiry also shows `000000.00`. | — | — | No size-error handling is coded. Decide whether overflow must instead be rejected. |
| ACC-019 | Characterization: amount with more than two decimal places | New process | Select `2`; enter `1.234`; select `1`. | GnuCOBOL displays a successful credit and `001001.23`; inquiry also shows `001001.23`. | — | — | Decide whether to reject, round, or truncate excess precision. |
| ACC-020 | Characterization: nonnumeric amount | New process | Select `2`; enter `abc`; select `1`. | GnuCOBOL displays a successful credit and `001000.00`; inquiry also shows `001000.00`. | — | — | No explicit amount validation is coded; decide how invalid input should be handled. |
| ACC-021 | Characterization: negative amount input | New process | Select `2`; enter `-10`; select `1`. | GnuCOBOL displays a successful credit and `001010.00`; inquiry also shows `001010.00`. | — | — | Amount field is unsigned. Decide whether negative input must be rejected. |
| ACC-022 | Characterization: input longer than the amount field | New process | Select `2`; enter `998999.99`; select `1`. | GnuCOBOL displays a successful credit and `999999.90`; inquiry also shows `999999.90`. | — | — | The entered text exceeds the eight-character numeric field; agree on input limits and validation. |

## Program interface cases

These cases require a COBOL calling harness because the menu only sends
supported operations. They identify current module behavior; map them to
equivalent unit tests if the Node.js design exposes corresponding interfaces.
Start each case with a fresh process and pass six-character operation values,
padded with spaces as needed.

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status (Pass/Fail) | Comments |
|---|---|---|---|---|---|---|---|
| MOD-001 | Read initial balance | Fresh process; harness can call `DataProgram` | Call `DataProgram` with `READ` and a balance argument initialized to `42.00`. | The balance argument becomes `1000.00`. | — | — | |
| MOD-002 | Write and read balance | Fresh process; harness can call `DataProgram` | Call `DataProgram` with `WRITE` and `123.45`; change the balance argument to `0`; call with `READ`. | The read returns `123.45` in the balance argument. | — | — | Write updates in-memory storage, not a file or database. |
| MOD-003 | Unsupported data operation leaves state unchanged | Fresh process; harness can call `DataProgram` | Call with `OTHER` and balance `42.00`; inspect the argument; then call with `READ`. | The unsupported call leaves the argument at `42.00`; the subsequent read returns `1000.00`. | — | — | No error is reported by the current program. |
| MOD-004 | Unsupported account operation leaves balance unchanged | Fresh process; harness can call `Operations` and `DataProgram` | Call `Operations` with `OTHER`; then call `DataProgram` with `READ`. | `Operations` returns without an account operation or message; the read returns `1000.00`. | — | — | No error is reported by the current program. |
