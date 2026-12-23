# Day 8 field report: Meridian's systems

## 1. Summary for the COO

The claims team depends on four systems: ClaimDesk, CustomerHub, PolicyMaster and Finance.
Each system holds different information, so our program must collect information from the correct source.
During testing, we found three differences between the IT guide and actual system behaviour.
These differences affect premium calculations, policy eligibility checks and reliable access to policy information.
Before building the integration, we should confirm the correct data formats, policy dates and system access limits with IT.

## 2. The four systems, in one line each

- **ClaimDesk:** Holds claim details and status; we accessed it through an online service that returns claim information in JSON.
- **CustomerHub:** Holds customer contact details and customer records; we accessed it through an online service.
- **PolicyMaster:** Holds policy status, start dates, sum insured, covered members and waiting periods; we accessed it through an older service that returns XML.
- **Finance (FinPay):** Provides a daily CSV file containing premium payments received.

## 3. The three mismatches, and why they matter for claims

1. **Finance amount:** The guide says amounts are in rupees, but the observed CSV value `1845000` represents ₹18,450 in paise. Treating it as rupees would produce an incorrect premium amount and could affect financial checks.
2. **Policy start date:** For C-1208, CustomerHub showed `2021-10-01`, while PolicyMaster showed `01/10/2026`. Using the wrong date could lead to an incorrect waiting-period decision.
3. **PolicyMaster call limit:** The guide says 60 calls per minute. In a clean test, 10 calls succeeded and the 11th was refused with an HTTP 429 error (a message indicating too many requests). Building around the guide's limit could interrupt claim processing.

## 4. Trusted sources

We should trust **PolicyMaster** for the policy start date because the IT guide identifies it as the trusted source for policies and their coverage.

For claim C-1208, PolicyMaster showed a start date of 1 October 2026, while CustomerHub showed 1 October 2021. The claim involved joint replacement, which has a 24-month waiting period. Using CustomerHub's older date could incorrectly suggest that the waiting period had been completed. The date discrepancy must be verified with Underwriting before making an actual claim decision.

## 5. What we still need from IT

- Confirm whether Finance amounts are stored in paise or rupees and correct the guide.
- Investigate why CustomerHub and PolicyMaster show different policy start dates.
- Confirm PolicyMaster's actual call limit and advise on safe access for the integration.
- Confirm the correct technical contacts and access approval process for all four systems.
- Provide updated documentation before the integration is used for real claims.