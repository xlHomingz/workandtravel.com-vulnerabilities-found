# Remediation

The same story with the emails is on the [main page](../README.md#before-report-after-the-email-log-story-back-to-back).

## Before and after

| | Before (19 Nov 2026, 23:21) | After (22 Nov 2026, 20:15 and 20:18) |
|---|---|---|
| Request to `https://workandtravel.com//wp-json/forms/v1/email-logs` | Returned a list of records with personal data | Returned *access denied*, HTTP 401 |
| Proof | [Image 05](../assets/screenshots/05-form-submissions-endpoint-redacted.png) | [Image 07](../assets/screenshots/07-after-report-access-denied.png), [Image 08](../assets/screenshots/08-after-report-access-denied-raw.png) |

![Access denied](../assets/screenshots/07-after-report-access-denied.png)
![Access denied, raw view](../assets/screenshots/08-after-report-access-denied-raw.png)

This is the standard WordPress reply when a request has no permission. It is what you expect when a route is limited to logged-in administrators.

## What this proves

- The exposure I reported could no longer be read without a login on 22 Nov 2026 at 20:15, and again at 20:18.

## What it does not prove

- **When** it was fixed. The window is 20 Nov 2026, 03:28 to 22 Nov 2026, 20:15 (64 hours 47 minutes).
- **Why** it was fixed. My report is the obvious reason, and I remember about one day, but the company never said so.
- That data read by others, if any, stayed safe. I have no information about that.
- That the root cause is solved. Closing one route does not show that similar routes or older log data were checked.

## Other observations

Only F-01 is shown as closed. On 22 Nov 2026 (between 20:24 and 22:48) the API description (F-02) and an open lookup (F-04) were still reachable. The chatbot error (F-03) had gone away by itself. Because of this, **I suggest not making this repo public until those items are reported and fixed.** See [lessons learned](lessons-learned.md).
