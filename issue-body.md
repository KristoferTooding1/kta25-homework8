**Describe the bug**
On the Toolshop registration page, a password of 6 or 7 characters that meets every other rule (uppercase, lowercase, number, symbol) is blocked with the error **"Password must be minimal 6 characters long."** The error names a limit the password already meets. The real minimum is **8**: the hint under the same field says "Be at least 8 characters long", the API answers `"The password field must be at least 8 characters."`, and an 8-character password is accepted. The user is told the wrong rule and cannot tell from the message how to fix the input.

- Area: Customer registration → Password field (client-side validation message)
- Severity: **Minor**
- Priority: **Medium**

**To Reproduce**
Steps to reproduce the behavior:
1. Open https://practicesoftwaretesting.com/auth/register (not logged in). Open DevTools (Console + Network).
2. Leave all other fields empty. Click the 👁 button next to Password to show the text.
3. Type `Ab1!xyz` in **Password** (7 characters: uppercase, lowercase, number and symbol).
4. Click **Register**.
5. Look at the red error box under "Password strength".
6. Repeat with `Ab1!xy` (6 characters). Same result.
7. Control: repeat with `Ab1!xyzw` (8 characters). The password error disappears.

**Expected behavior**
The error states the rule that is actually enforced, matching the hint and the API:
"Password must be at least 8 characters long." The hint, the client validator and the API should all use the same minimum (8).

**Actual behavior**
| Password typed | Length | Error shown | Request sent? |
|---|---|---|---|
| `Ab1!x` | 5 | Password must be minimal 6 characters long. | No |
| `Ab1!xy` | 6 | Password must be minimal 6 characters long. | No |
| `Ab1!xyz` | 7 | Password must be minimal 6 characters long. | No |
| `Ab1!xyzw` | 8 | *(no password error)* | Yes (when the rest of the form is valid → `201 Created`) |

- The 6- and 7-character passwords already meet the "minimal 6" rule shown in the message, yet they are still rejected.
- On the same screen the hint list shows "Be at least 8 characters long" in grey (not met) and the other three rules in green (met), so the page contradicts itself.
- With an empty password the field shows "Password must be minimal 6 characters long." together with "Password can not include invalid characters."

**Screenshots**
**7 characters (`Ab1!xyz`):** rejected with "minimal 6 characters". The hint says 8, and the other three rules are green.

![7-character password rejected](https://raw.githubusercontent.com/KristoferTooding1/kta25-homework8/main/evidence-pw-7chars.png)

**6 characters (`Ab1!xy`):** same message.

![6-character password rejected](https://raw.githubusercontent.com/KristoferTooding1/kta25-homework8/main/evidence-pw-6chars.png)

**8 characters (`Ab1!xyzw`, control):** no password error.

![8-character password accepted](https://raw.githubusercontent.com/KristoferTooding1/kta25-homework8/main/evidence-pw-8chars.png)

Raw console/network logs from the session: https://github.com/KristoferTooding1/kta25-homework8/tree/main/logs

**Logs**
Console: no JavaScript error is thrown. Validation fails silently on the client. The only console errors are the unrelated `401 Unauthorized` session checks that appear on every anonymous page load.

Network: for 6- and 7-character passwords **no** `POST /users/register` request is sent; the Angular form blocks it. The backend's own rule, checked directly against the API:
```
POST https://api.practicesoftwaretesting.com/users/register
{"first_name":"Kris","last_name":"Tester","dob":"1995-05-05","phone":"5551234","email":"<unique>@x.io",
 "password":"Ab1!xyz","address":{"street":"Main","city":"Tallinn","state":"Harju","country":"EE","postal_code":"10111"}}

HTTP 422 Unprocessable Content
{"password":["The password field must be at least 8 characters."]}
```
Same request with an 8-character password `Ab1!xyzw` → `201 Created`.
The front-end message ("minimal 6") disagrees with both the hint and the API ("at least 8"). Most likely a stale string or wrong constant in the client-side validator.

**Desktop (please complete the following information):**
 - OS: Windows 10 Pro 22H2 (build 19045)
 - Browser: Google Chrome
 - Version: 158.0.8127.88
 - App: Toolshop v2.5, built 2026-11-26, Angular 20.0.5 (version in page footer)

**Smartphone (please complete the following information):**
 - Not tested

**Additional context**
**Why this defect and severity/priority:** I chose it because the page contradicts itself on one screen (hint says 8, error says 6, API says 8) and it reproduces 100% of the time with no setup. Severity is **Minor** because nothing breaks and no data is lost (an 8+ character password still registers fine), but priority is **Medium** because it sits on the sign-up path every new customer goes through, a user who believes the error will keep retrying 6–7 character passwords and may give up, and the fix is a one-line message change.

Other defects found in the same session (not filed here, see notes): an 18th birthday today is rejected ("must be 18 years old") while a 75-year-old is accepted despite "must be younger than 75"; `Abcdefg1` is rejected with "Password can not include invalid characters" although nothing invalid is in it (a symbol is missing).

<details><summary><b>Charter & session notes</b></summary>

# Exploratory session — Toolshop (practicesoftwaretesting.com)

## Charter (written before exploring)
Explore the **Toolshop's user-input forms (Sign up / Register, Contact, Login, Search)**
with **Goldilocks values (empty, one character, far too many), boundary dates, and DevTools console + network capture**
to discover **missing or wrong input validation and misleading error messages**.

## Tour: Saboteur
The saboteur tour deliberately feeds the product hostile or extreme input to see whether it
defends itself. My charter is about validation and error messages, so that tour fits
better than the money tour (cart/checkout is already covered by issue #16) or the guidebook
tour (following the happy path won't show validation gaps).

## Time box
Shortened session (~20 min, shortened from the suggested 45–60 min). Date: 2026-11-30.
Tooling: Chrome 158 driven by Playwright, with console + network listeners (same data as the DevTools Console/Network tabs), plus screenshots per step.

## Notes

**Covered (in order):**
1. Recon of Register and Contact forms: no `maxlength` or `required` attributes on any register input; all limits are enforced by Angular validators or by the API.
2. Register, empty form (zero): every field shows a "required" error. The password field shows three errors at once, including "Password must be minimal 6 characters long." and "Password can not include invalid characters." for an empty field. **Surprise:** the hint under the field says "at least 8 characters".
3. Register, one character in every name/city/state field, phone `1`: account created (201). Phone `1` is accepted as a valid phone number.
4. Register, far too many (300-char first and last name): API 422, "first name … not greater than 40", "last name … not greater than 20". The limit only shows up after a server round trip.
5. Register, realistic 21-char last name `Papadopoulos-Kowalski`: rejected (20-char limit). Real surnames can be longer.
6. Register, password boundaries with every other rule met: 5, 6 and 7 chars all blocked with "Password must be minimal 6 characters long."; 8 chars accepted. **Chosen defect.** The API itself says "The password field must be at least 8 characters."
7. Register, `Abcdefg1` (no symbol): error says "Password can not include invalid characters", but nothing invalid is in it; a symbol is missing. Misleading message.
8. Register, DOB boundaries (today = 2026-11-30, server `Date` header also 30 Nov):
   - future date and today: "Customer must be 18 years old." (correct)
   - 2008-11-30 (18th birthday today): **rejected**, "must be 18 years old". Off by one.
   - 2008-11-29: accepted.
   - 1951-11-30 (exactly 75) and 1951-11-29 (75 years + 1 day): **accepted**, though the rule says "must be younger than 75".
   - 1800-01-01: rejected, "younger than 75".
   - 2000-02-30: client error "valid date in YYYY-MM-DD format" (correct).
9. Register, phone `abc-not-a-phone`: "Only numbers are allowed." (correct)
10. Contact: empty shows required errors (OK). 1-char message gets "minimal 50 characters". 5000 chars gets API 422 "must not be greater than 250 characters". No counter and no hint about the 250 limit before submitting.
11. Search: `""`, `x` and a 1000-char string fired no `/products/search` request and the default product list stayed on screen with no feedback. `<b>pliers</b>` was sent as-is, returned 0 results and was echoed as plain text (no HTML injection).

**Background noise:** every anonymous page load logs a 401 "Unauthorized" console error (session check), plus an `.avif` preload warning. Not filed.

**Questions raised:**
- Is the search minimum length intentional? Nothing tells the user why their search did nothing.
- Why is the last-name limit (20) half the first-name limit (40)?
- Should the age check use `>=` on the birthday (18th birthday today should pass)?

**Not covered (out of time / out of charter):**
- Login (lockout after N failures, error wording), forgot password, and profile edit (Update/Delete of the created account, i.e. the U and D of CRUD).
- Contact form file attachment (size/type limits).
- Postcode autofill behaviour; country list.
- SFDIPOT areas not touched: Platform (mobile, other browsers), Time (time-zone effect on the age check), Operations (concurrent sessions), and other languages (the language selector).

**Candidates for the bug report:** (a) wrong password-length error message, (b) age 18 on the birthday rejected, (c) misleading "invalid characters" message.
I picked (a): fully deterministic, needs no date arithmetic to reproduce, and the UI contradicts itself on one screen.


</details>
