# Example: logging returns from an inbox

An illustrative example, not a client.

1. **Trigger:** a new email arrives in the returns inbox.
2. **Input:** the email body, the subject line, and any attached returns form.
3. **Source of truth:** the order system for the order number, customer and items; the returns form for the reason and condition. If the email and the form disagree, the form wins and the disagreement is listed.
4. **Output:** one row in the returns sheet: date, order number, customer, items, reason, condition, and a status of "logged" or "needs a person".
5. **Destination:** the returns sheet, plus a label on the email so everyone can see it has been logged.
6. **Never:** never approve a refund, never reply to the customer, never change an existing row, never log a return whose order number is not in the order system.
7. **Exception owner:** the coordinator, who checks the "needs a person" rows at midday and at four.

Notice how short it is, and how much work the "never" line does: it keeps the system on the reading-and-logging
side, where mistakes are cheap, and keeps refunds and customer replies with a person.

---
From [AI job templates](https://github.com/MariusGithub13/ai-job-templates) · CC BY 4.0
