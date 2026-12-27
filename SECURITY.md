# MediReuse security report, 27 Dec 2026
Not production-ready: the database and auth tests have not been run.

## Executed here
- PASS: input validation rejected a bad phone, bad OTP format, non-UUID id and negative quote.
- PASS: photo upload rejected a non-image, a 5 MB file and a signed-out caller (stubbed Supabase).
- PASS: pattern search for service-role/secret keys, JWT prefix and passwords found none.
- PASS: layout of 6 pages at 360/390/768/1024/1440 px (components with stand-in data and icons, not a running Next.js app).
  Found and fixed: admin page overflow at 360 and 390 px.

## NOT executed (reviewed in code only)
RLS, IDOR, role escalation, real OTP, MFA, session expiry and logout, storage policies, signed URLs,
payment transitions, security headers, CAPTCHA, dependency audit, production build.

## Findings
| Severity | Finding | Status |
|---|---|---|
| High | OTP sending can be abused to run up SMS costs (Supabase Auth is callable directly) | OPEN until CAPTCHA is enabled; widget code added |
| High | Sellers could read admin notes | Fixed in 0002, untested |
| Medium | Seller could open admin screens (data still limited by RLS) | Fixed, untested |
| Medium | Direct Storage calls skip the file content check; no cap on unused uploads | Open |
| Medium | Before an admin enrols TOTP, anyone holding their phone could enrol | Open: enrol immediately |
| Medium | One admin can both record and confirm a payment; no proof or gateway check | Open |
| Medium | No throttle on listing submissions | Open |
| Low | Content-Security-Policy does not restrict scripts | Open |

## To close the High item
Create a Cloudflare Turnstile widget. Put the site key in NEXT_PUBLIC_TURNSTILE_SITE_KEY and the secret
in Supabase > Auth > Attack Protection. Lower the SMS rate limit there, and set a spend cap with the SMS provider.
