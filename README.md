<p align="center">
  <img src="assets/banner/banner.svg" alt="Responsible disclosure case study" width="100%">
</p>

# Exposed User Data: A Responsible Disclosure Story

This is the true story of how I found a public web address on the **Work & Travel** website that showed people's personal details. I reported it, and this repo shows what happened next.

**By:** Agil Mammadov · **When:** 19 to 22 November 2026 · **Times:** UTC+4 (Azerbaijan)
This repo is only for learning and showing my work. Please do not test these sites.

---

## The short version

| | |
|---|---|
| **What I found** | A public web address showed form data from real people: **full names, phone numbers, emails, cities and the program they asked about**. You did not need a password. |
| **What I did** | I emailed the company in private on **20 Nov 2026 at 03:28**. I attached one screenshot and asked who to talk to. |
| **What changed** | On **22 Nov 2026 at 20:15** the same address said "access denied". I think it was fixed about one day after my email, but I only have a check from two days later. So the exact time is not known. |
| **What happened next** | I wrote again on **22 Nov at 20:16**. I said it looked fixed and I had more to report. That evening I saw **no reply, no thanks, and no contact person**. |

<p align="center">
  <img src="assets/diagrams/timeline.svg" alt="Timeline" width="100%">
</p>

> **Why this matters.** The people in the data wanted to join exchange programs. Anyone who found the address could read their contact details. The fix was good. But no one told me it was received. A reporter then does not know if the problem is closed, or if it is safe to say more.

---

## Main finding: personal data on a public address

A WordPress REST address on the main site returned a list of **form logs**. Each item was what a person typed into a contact form. The address was:

```
https://workandtravel.com//wp-json/forms/v1/email-logs
```

<p align="center">
  <img src="assets/screenshots/05-form-submissions-endpoint-redacted.png" alt="Screenshot of the public response with names, phones and emails covered by black boxes" width="92%">
</p>
<p align="center"><sub><b>Image 05.</b> What I saw on 19 Nov 2026 at 23:21. The full address is shown. I covered the names, phone numbers and emails with black boxes to protect those people. Everything else is unchanged. The newest records were from 18 Nov, so the data looked fresh.</sub></p>

**In simple words:** it is like a desk where visitors write their name, phone and email on a sheet. Then someone tapes the sheet to the outside window. Anyone passing by can read it. Here the "window" was a web address with no password.

**What the proof shows**

- Records had a name, phone, email, city and program.
- No login was needed.
- I only saw a few records. **I do not know how many records there were.** I do not know if anyone else saw them.

**What I do not say:** I do not say there was a database hack, or that I got admin access, or that anyone misused the data.

---

## Types of things I saw

More detail is in [docs/findings.md](docs/findings.md).

| Type | What I saw | How sure am I? |
|---|---|---|
| **A. Personal data public** | Form data readable with no login (Image 05) | **Sure.** Later closed. |
| **B. Public API description** | A file that describes the chat backend, about 35 paths, with default text for an AI helper | **Sure.** Still open on 22 Nov. |
| **C. Raw AI error shown** | The chatbot showed a "no credits left" error from the AI company | **Sure.** It was temporary. |
| **D. Open lookups** | A yes/no check ("is this ID blocked?") worked with no login | **Sure** for one. Others come from my notes. |
| **E. Protected admin functions** | Admin and bot actions said "unauthorized" or "local only" | **Protected** (from my notes) |
| **F. Open questions** | Some write actions gave a form error before any login check. An admin page takes its token in the address. | **Not sure.** I did not test them. |

**About "openai.json":** I first remembered a file with OpenAI prompts. My saved copy shows the real name is **`openapi.json`**. It is a description of the API. It has one default AI instruction text and one message template. I saw no keys or passwords in the text I read. Having prompts in that file is a design question. It is not proof of a hack.

---

## How it started

Websites can have a `robots.txt` file. It tells search engines which pages to skip. Anyone can read it. Sometimes it hints at parts of a site that owners forget. I opened it for workandtravel.com and followed the paths. A browser tab named `robots.txt` shows in [Image 03](docs/discovery.md#image-03). I did not save the file itself, so I do not copy its content here.

After that I only opened pages in a normal browser and read the answers. I stopped when a page asked for a login. See [docs/discovery.md](docs/discovery.md).

---

## Pictures

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/06-report-attachment-redacted.png" alt="Screenshot sent with the first report, personal values covered"><br><sub><b>Image 06.</b> The one screenshot I sent with my 20 Nov email (personal values covered).</sub></td>
    <td width="50%"><img src="assets/screenshots/07-after-report-access-denied.png" alt="Same address now says access denied"><br><sub><b>Image 07.</b> 22 Nov, 20:15. The same address now says <i>access denied</i> (HTTP 401).</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/02-chat-widget-upstream-error.png" alt="Chatbot showing a raw AI error"><br><sub><b>Image 02.</b> The chatbot shows a raw AI error. 19 Nov, 22:53.</sub></td>
    <td width="50%"><img src="assets/screenshots/09-api-spec-ai-config-fields.png" alt="API description with AI instruction text"><br><sub><b>Image 09.</b> The API description. 22 Nov, 20:24.</sub></td>
  </tr>
</table>

All 17 images are explained in [docs/discovery.md](docs/discovery.md) and [evidence/README.md](evidence/README.md). The full email thread is in [evidence/emails](evidence/emails/email-thread.md).

---

## Telling the company

1. **20 Nov, 03:28:** I emailed the company's public info address. I said I found security problems, had not shared them with anyone, and wanted the right contact. I attached one screenshot. I kept the details back until I had a contact.
2. **20 to 22 Nov:** The open address was closed. I think it took about a day. My records only show it was closed by 20:15 on 22 Nov.
3. **22 Nov, 20:16:** I wrote again. I said it looked fixed, I had more to report, and I wanted a reply and a contact first.
4. **22 Nov, 22:08:** My saved email thread showed two messages, both from me.

I do not know why no one replied. Inboxes get busy and mail gets missed. The point is simple: **a fix with no reply leaves the reporter guessing.** More in [docs/responsible-disclosure.md](docs/responsible-disclosure.md).

---

## What I learned

- **"Public on purpose" is not "safe".** Files like `robots.txt` and API descriptions are meant to be read. The things they point to still need protection.
- **Keep less evidence.** The best proof of personal data is also the most risky to keep. Next time I will cover it when I take the screenshot.
- **Give a few details in the first email.** My first email was too short. One clear sentence about the type of problem would help the company send it to the right person.
- **Replying is part of security.** A short "we got it, thank you" costs almost nothing.
- **Look for a security contact first.** A security email or a `security.txt` file is better than a general inbox. I did not find one.

More in [docs/lessons-learned.md](docs/lessons-learned.md).

---

## Repo map

| Path | What is inside |
|---|---|
| [docs/overview.md](docs/overview.md) | Background and how I worked |
| [docs/discovery.md](docs/discovery.md) | Step by step story with images |
| [docs/findings.md](docs/findings.md) | Each thing I saw and how sure I am |
| [docs/timeline.md](docs/timeline.md) | Events in order, with time sources |
| [docs/responsible-disclosure.md](docs/responsible-disclosure.md) | What I sent and what happened |
| [docs/remediation.md](docs/remediation.md) | Before and after the fix |
| [docs/lessons-learned.md](docs/lessons-learned.md) | What I learned |
| [evidence/README.md](evidence/README.md) | List of evidence and file hashes |
| [evidence/emails/](evidence/emails/email-thread.md) | The full email thread (text and PDF) |
| `assets/` | Banner, diagram and screenshots |

---

## Disclaimer

This repo is for **learning, documentation and responsible disclosure** only. It has no passwords or keys. It is not a guide to repeat what I did. I did not have permission from the company before I looked. Laws are different in each country. I am not a lawyer. Please do not test these systems. If you find a problem anywhere, report it in private and fast.

Everything here is from my records up to 22 November 2026. The company has not commented. I do not claim to know what the company meant or planned.

License: [MIT](LICENSE).
