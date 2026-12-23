# Meridian's systems map

## ClaimDesk

- **What it holds:** Claim ID, customer ID, policy number, claim type, amount claimed, incident date, received date and claim status.
- **Trusted source for:** Claims and their status.
- **Owner (who says yes to access):** Claims Operations. Technical contact: IT team.
- **How we connect (ladder step and how):** Step 1 – Official API. Use the JSON API with `GET /claims` or `GET /claims/{claim_id}`.
- **How fresh is the data:** Claim information is available when requested through the API. Handlers manually update claim status.
- **Does the IT guide match what you saw?** Yes. I successfully retrieved claim details and status using `pull_claim.py`.
- **Exit plan:** If the API stops working, contact the IT team and Claims Operations. Do not automate the screen or access the database directly without approval.

## CustomerHub

- **What it holds:** Customer ID, name, city, phone number, date they became a customer and their policies.
- **Trusted source for:** Customer contact details.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** Step 1 – Official API. Use `GET /customers/{customer_id}`. It returns JSON.
- **How fresh is the data:** Available when requested through the API. The policy start date is supposed to be copied from PolicyMaster and kept updated.
- **Does the IT guide match what you saw?** Partly. The API worked, but the guide's claim that CustomerHub and PolicyMaster always show the same policy start date was incorrect. C-1208 showed different dates.
- **Exit plan:** Contact Sales and Service and the IT team to investigate the date mismatch. Use PolicyMaster for policy information.

## PolicyMaster

- **What it holds:** Policy holder, product, status, start date, sum insured, covered members and waiting periods.
- **Trusted source for:** Policies and what they cover.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer.
- **How we connect (ladder step and how):** Step 1 – Official API. Use `GET /policy?no={policy_no}`. It returns XML.
- **How fresh is the data:** Available when requested through the API.
- **Does the IT guide match what you saw?** Partly. The API and XML format matched the guide, but the guide claimed 60 calls per minute. In my clean test, 10 calls succeeded and the 11th was refused with HTTP 429.
- **Exit plan:** Keep calls low, handle HTTP 429 errors and contact Raghav Iyer or Underwriting if access or the service changes. Do not write to PolicyMaster.

## Finance file (from FinPay)

- **What it holds:** Premium payments received during the current policy year, one row per payment.
- **Trusted source for:** Money received.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** Step 3 – File drop. Read the CSV file from `finance-drop`, named `premiums_paid_YYYY-MM-DD.csv`.
- **How fresh is the data:** FinPay puts a file in the shared folder every night at 2 am. It is complete for the previous day; payments made today appear tomorrow.
- **Does the IT guide match what you saw?** Partly. The CSV file and columns matched, but the guide says the amount is in rupees. The observed amount `1845000` represents ₹18,450, so it is stored in paise.
- **Exit plan:** If the file is missing or its format changes, contact Finance. Do not assume missing rows mean premiums are unpaid. Validate the file and convert paise to rupees before using amounts.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | The guide identifies ClaimDesk as the trusted source for claims and their status. |
| Customer's phone | CustomerHub | The guide identifies CustomerHub as the trusted source for customer contact details. |
| Policy start date | PolicyMaster | It is the trusted source for policies. C-1208 showed that CustomerHub's date can differ. |
| Premium paid | Finance file (FinPay) | It is the trusted source for money received. Convert the stored amount from paise to rupees. |