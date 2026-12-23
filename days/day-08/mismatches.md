# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

- **The guide says:** The Finance CSV `amount` is in rupees (for example, 14800).
- **What I saw (and the command):**
  `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`

  Output: `MM-POL-23310,2026-27,1845000,10/06/2026,FP-88103`

  The amount is actually stored in paise. 1,845,000 paise = ₹18,450.
- **What would go wrong if we trusted the guide:** The program would interpret the amount incorrectly, potentially showing an incorrect premium and making wrong financial checks.

## Mismatch 2

- **System:** CustomerHub and PolicyMaster
- **The guide says:** CustomerHub's policy_start is copied from PolicyMaster, IT keeps it updated, and both systems always show the same start date.
- **What I saw (and the command):**
  Command: `python3 pull_claim.py C-1208`

  CustomerHub shows policy start date 2021-10-01.
  PolicyMaster shows policy start date 01/10/2026.

  The dates differ. PolicyMaster is the trusted source for policies and what they cover.
- **What would go wrong if we trusted the guide:**
  The claim involves joint replacement, which has a 24-month waiting period. Using CustomerHub's older date could make us incorrectly believe the waiting period is complete and approve a claim that is not yet eligible. We should use PolicyMaster's date.

## Mismatch 3

- **System:** PolicyMaster
- **The guide says:** PolicyMaster allows 60 calls per minute for all users together.
- **What I saw (and the command):**
  Command: `python3 check_limit.py`

  After waiting one full minute for a clean test:
  - Calls 1–10: answered successfully.
  - Calls 11–15: refused with HTTP 429 – TOO MANY CALLS. TRY LATER.

  This observed behaviour does not match the guide's stated limit of 60 calls per minute.

- **What would go wrong if we trusted the guide:**
  A program making 60 calls per minute could receive repeated HTTP 429 errors, interrupt claim processing and affect other PolicyMaster users.