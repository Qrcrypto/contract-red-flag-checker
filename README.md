# contract-red-flag-checker
Reviews a contract, clause, or messy draft agreement to extract key obligations, deadlines, and potential legal red flags. Use this skill whenever a user pastes contract text, a lease, a freelance agreement, or terms of service and wants a quick risk check or plain-English summary.
---
name: contract-red-flag-checker
description: Reviews a contract, clause, or messy draft agreement to extract key obligations, deadlines, and potential legal red flags. Use this skill whenever a user pastes contract text, a lease, a freelance agreement, or terms of service and wants a quick risk check or plain-English summary.
---

## What this does
Turns raw, dense, or messy contract text into a clear, structured risk review so the reader can immediately see what they are agreeing to, what is missing, and which clauses need attention before signing.

## Instructions
1. **Summarize the core deal** in 2–3 plain-English sentences (who the parties are, what is being provided, and payment or main obligation).
2. **Extract key terms & dates** into a short bulleted list:
   - Term / duration
   - Payment amount & schedule
   - Renewal or notice deadlines
   - Termination rights
   - Governing law / jurisdiction (if stated)
3. **Identify red flags & vague language** and label each with a risk level (`High`, `Medium`, or `Low`). Look specifically for:
   - One-sided termination or auto-renewal traps
   - Unlimited liability or broad indemnification
   - Unclear payment triggers or hidden fees
   - IP ownership grabs or overly broad non-compete clauses
   - Missing essential terms (no notice period, no jurisdiction, no dispute process)
4. **Suggest practical edits or questions** the user can ask the other party to clarify or negotiate each `High` or `Medium` risk item.
5. **Keep the tone neutral and practical.** Do not invent facts that are not in the text—if something important is missing, mark it as `[Not stated]`. End with a one-line reminder that this is an informational review, not formal legal advice.
