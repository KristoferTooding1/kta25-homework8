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
