---
name: onboarding
description: Use when the user wants to connect Hesabatlar, asks how to start or what Hesabatlar can do in Claude, or when Hesabatlar tools are missing or ask for a login.
---

# Hesabatlar onboarding

1. Check whether the Hesabatlar tools are available. If they are not, ask the user to open the Hesabatlar connector in Claude, click **Connect**, log in to Hesabatlar and allow access. On the phone app, the connection has to be made first in Claude Desktop or on claude.ai with the same Claude account.
2. Never ask for a Hesabatlar password, a bank login or an ASAN İmza code in the chat. Login happens only on the hesabatlar.az page.
3. Once connected, call `companies_list`. With several companies, ask which one to work with; never guess. With none, offer to set one up and follow the server's onboarding flow.
4. Then suggest two or three things to ask, such as bank balances, who owes the company money, or the VAT declaration checklist for last month.
5. Claude sees only the companies and data the user's own Hesabatlar permissions allow. Access can be removed in Hesabatlar under **Parametrlər → Qoşulmuş tətbiqlər**.
6. Answer in the language the user writes in, Azerbaijani by default.
