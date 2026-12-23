# Message to Farhan

**Subject: Clarification needed on three IT guide discrepancies**

Hi Farhan,

While working on the claims integration exercise, I noticed three differences between the IT systems guide and the actual system responses.

1. **Finance amount:** The guide says the CSV amount is in rupees. However, the observed value `1845000` appears to be in paise (₹18,450 after conversion).
2. **Policy start date:** For policy `MM-POL-28807`, CustomerHub showed `2021-10-01`, whereas PolicyMaster showed `01/10/2026`.
3. **PolicyMaster call limit:** The guide mentions 60 calls per minute. In my clean test, the first 10 calls succeeded, but the 11th was refused with HTTP 429.

Could you please help verify these details with the respective system owners and advise which values and limits our integration should follow?

I have documented the commands and observations in the mismatch worksheet.

Thank you for your guidance.

Regards,  
bindu