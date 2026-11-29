---
name: do-not-call-registry
category: Government & Civic
description: Use when the user wants to stop telemarketing calls to an Israeli phone number, or to check or undo that. Israel's national Do Not Call registry, "Al Titkasher Elai" (מאגר "אל תתקשר אלי", dnc.fta.gov.il), is run by the Consumer Protection and Fair Trade Authority (הרשות להגנת הצרכן ולסחר הוגן). It has been free since November 2022, and since 1 January 2023 businesses may not make marketing calls to listed numbers. Mobile (נייד) and landline (נייח) numbers are covered. This skill walks the user through the gov.il online form in their signed-in Chrome to register a number, remove one or check its registration date. Verification is a one-time code that the user types in themselves. It also covers the phone, WhatsApp and complaint routes. Trigger phrases: "stop marketing calls", "stop telemarketing", "do not call list Israel", "register my number on the do not call registry", "al titkasher elai", "אל תתקשר אלי", "block spam calls Israel", "too many sales calls", "complain about a marketing call", "check if my number is on the do not call list".
---

# Israel Do Not Call Registry (אל תתקשר אלי)

Registers an Israeli phone number on the national registry that bars businesses from making marketing calls to it. Free, takes about two minutes, and needs a phone that can receive the verification code.

- **Portal:** https://dnc.fta.gov.il. The "טופס הרשמה אונליין" button opens the gov.il form at `https://govforms.gov.il/mw/forms/Registration@Cpfta.gov.il`.
- **Run by:** the Consumer Protection and Fair Trade Authority (הרשות להגנת הצרכן ולסחר הוגן).
- **Legal basis:** Consumer Protection Law, Amendment 61 (passed November 2020). Registration opened November 2022, and the ban on calling listed numbers started on 1 January 2023.
- **Other routes:** an automated line on 1-800-071-171, a staffed line on 1-800-071-170 (Sunday to Thursday, 09:00–13:00 per the portal), and WhatsApp (link on the portal home page).

## What it does and doesn't stop

- **Stops:** marketing calls from businesses that follow Israeli law. They must check the registry before calling.
- **Exceptions (calls still allowed):** you contacted the business first, you have an ongoing transaction with it, or you gave explicit written consent.
- **Doesn't stop:** scammers, robocalls from abroad, or anyone who ignores the law. For those, use a call-screening step on the phone line, such as asking unknown callers to say their name, or a blocklist.
- **Complaints:** can be filed about a business that calls 15 or more days after you registered (per Kol Zchut, `kol-zchut-lookup` → "מאגר אל תתקשר אליי").
- **Not separately confirmed:** whether a VoIP-hosted geographic number (for example a 02/03 number on Twilio) is accepted. Try it as נייח; the verification code has to reach that number.

## Procedure: register a number (verified 2026-11-29)

Run this in the user's signed-in Chrome (Claude in Chrome), or give the user these steps to follow themselves.

1. Open https://dnc.fta.gov.il and click **טופס הרשמה אונליין** (online registration form). It opens the gov.il form and assigns a request number (מספר בקשה).
2. On the main screen (מסך רישום ראשי), choose:
   | Hebrew | English | Pick |
   |---|---|---|
   | האם ברצונך לבצע את הפעולה עבורך או עבור אדם אחר? | For yourself or someone else? | עבורי (for me), or אדם אחר (someone else) |
   | בחר את הפעולה הרצויה | Action | רישום מספר למאגר – חוסם שיחות שיווק (register, blocks marketing calls). The others are הסרת מספר מהמאגר (remove) and בירור מועד הרישום למאגר (check the registration date) |
   | בחר בסוג המספר | Number type | נייד (mobile) or נייח (landline) |
   | הזן מספר טלפון נייד | Phone number | local format, e.g. `05XXXXXXXX` |
3. **The radio buttons can ignore a click on their label.** If a choice doesn't stick in the screenshot, click the circle itself. The number field only appears after the number type is chosen.
4. After the number is entered, a popup asks to verify it: **קבלת קוד במסרון (SMS)** (code by SMS) or **אני רוצה לקבל קוד בהודעה קולית** (code by voice call). Pick SMS unless the number can't receive texts.
   - **If calls to that number are forwarded** (for example to a call centre or a home phone menu), the voice code follows the forward and is lost. Texts are not forwarded, so use SMS.
5. **The code expires 3 minutes after it is sent.** The user types it in themselves; never ask them to read it to you. **לא קיבלתי את ההודעה, שלחו לי שוב** resends it.
6. When the code is accepted, the form submits. The success screen says **הטופס נשלח בהצלחה** (form sent successfully) and shows the request number, with buttons to view (צפייה בטופס), download (הורדה) or print (הדפסה) the form.
7. Record the number, the date and the request number where the user keeps such things. They need the date to know when complaints become possible.

In the 2026-11-29 run, registering one's own mobile asked for **no ID number**: the phone, the SMS code and submit were the whole flow. If a later version of the form asks for a Teudat Zehut, the user types it in themselves.

## Remove or check

Same form: pick **הסרת מספר מהמאגר** (remove) or **בירור מועד הרישום למאגר** (check the registration date) in step 2. Verification works the same way. These two routes were not walked through on 2026-11-29.

## Output

```
Registered: 05X-XXX-XXXX (mobile) on the Do Not Call registry
Date: YYYY-MM-DD   Request number (מספר בקשה): NNNNNNN
Complaints possible from: YYYY-MM-DD (+15 days)
Not covered: scam calls, calls from abroad, businesses you already deal with.
```

## Out of scope

- Filing a complaint against a business. That's a separate form on the portal; point the user to it.
- Spam SMS and email. Those fall under the Communications Law (section 30A, "חוק הספאם"), not this registry.
- Blocking calls on the handset or phone line itself.
