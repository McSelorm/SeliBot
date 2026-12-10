# 🛠️ SeliBot · Company Edition

### A private IT helpdesk bot that only your staff can open

**Author:** Selorm Yao Junior Ahiabor ([@McSelorm](https://github.com/McSelorm)) · System Administrator & Ethical Hacker
**Tools:** HTML, CSS, JavaScript, WebCrypto (AES-256-GCM, PBKDF2) · optional Claude API

---

## What it is

SeliBot is an IT helpdesk in the browser. It walks staff through common fixes (Wi-Fi, printers, slow PCs, viruses, Linux errors, hacked accounts), checks suspicious **messages, links and passwords**, and sends unsolved problems to the IT technician on WhatsApp. With the company's AI key it can answer any IT question. It is told to answer **IT help desk questions and IT tasks only**.

This edition is **locked**: the website is public, but its content is **encrypted**. Without a valid personal access key, all anyone can see is a lock screen and scrambled data.

![Lock screen](docs/lock-screen.png)

---

## How the lock works (the security design)

```mermaid
flowchart LR
    A["private/app.html<br/>(the real app + company AI key)"] -->|AES-256-GCM| B["Encrypted app<br/>(public index.html)"]
    K["Random content key"] -.encrypts.-> B
    P1["Owner's key (120 bits)"] --> J{{"key + secret passphrase"}}
    P2["Passphrase (only in the owner's head)"] --> J
    J -->|PBKDF2-SHA256, 1,000,000 rounds| W1["unlocks the content key"]
```

- **Real encryption, not a fake password box.** The app is encrypted with a random 256-bit key using AES-256-GCM, through the browser's built-in WebCrypto. A normal "password" check in JavaScript can be skipped by anyone who reads the code; this can't, because the app isn't in the code at all until it is decrypted.
- **Two factors: something you have + something you know.** The access key (like `SELI-7K2M-…`, **120 random bits**) is combined with a **secret passphrase** that is never stored anywhere: not in the file, not in the browser. A stolen key alone opens nothing.
- **Slow to guess:** key + passphrase go through **PBKDF2-SHA256 with 1,000,000 rounds** before they can unlock anything, and the lock screen slows down after each wrong try. With a 120-bit key, guessing would take longer than the age of the universe.
- **Auto-lock:** after 15 minutes without use (you can change this), SeliBot locks itself and asks for the passphrase again. The 🔒 **Lock** button locks it right away and forgets the remembered key.
- **Owner-only or a small team:** keep just your own name for owner-only access. Add names to give trusted people their own key. Removing someone = make new keys without them and upload the new `index.html`; their old key stops working.
- **Secrets stay secret:** the company's Claude API key lives **inside** the encrypted app. The public file contains no API key, no app text and no staff names. The automated tests check this.
- **Nothing private reaches GitHub:** `.gitignore` blocks the `private/` folder and the keys file.
- **Honest limits (where real attacks happen):** the maths is not the weak point. The risks are around it: (1) someone taking over the **GitHub account** and replacing `index.html` with a fake lock screen, so **turn on GitHub 2-factor authentication**; (2) **malware** on the owner's computer reading what is typed, so keep Windows Security on and the system updated; (3) a **written-down passphrase**. Forgot the passphrase? There is no back door. Make new keys with the Key Maker from `private/app.html`.

---

## Files

| File | Uploaded? | What it is |
|---|---|---|
| `index.html` | ✅ yes | The **locked** SeliBot (made by the Key Maker) |
| `key-maker.html` | ✅ yes | Makes the locked `index.html` and one key per person. Runs offline in your browser |
| `private/app.html` | ❌ **never** | The unlocked app (source) |
| `selibot-keys.txt` | ❌ **never** | The access keys |

![Key Maker](docs/key-maker.png)

---

## How to (re)make the keys

1. Open `key-maker.html` in your browser (double-click it).
2. Type your company name and WhatsApp number. For owner-only access keep **just your name**. Choose a **secret passphrase** (12+ characters, e.g. 4 random words) and remember it. It is never saved.
3. Optional: paste the company's Claude API key (from [console.anthropic.com](https://console.anthropic.com/)) so everyone gets AI mode.
4. Choose the file `private/app.html` and click **Make locked SeliBot + keys**.
5. Two files download: put **`index.html`** in this folder (replace the old one) and upload it. Send each person **only their own** key from `selibot-keys.txt`.

---

## Inside the app

![Unlocked SeliBot](docs/unlocked.png)

| Free (no AI needed) | With the company AI key |
|---|---|
| 12 step-by-step guides with follow-up questions | Answers any IT question, can search the web and shows sources |
| Scam message, link and password checkers (run on the device only) | Refuses non-IT requests ("I am the IT helpdesk…") |
| "Send my problem to the technician" on WhatsApp | Same safe-answer rules: never asks for passwords, PINs or OTPs |

![Scam checker](docs/scam-checker.png)

## How it was tested

Automated **Playwright** tests in headless Chrome: the Key Maker refuses short or mismatched passphrases and builds 120-bit keys; the locked file contains **no** API key, app text, names or passphrase; the key alone, a wrong passphrase and wrong keys are all refused; the passphrase is never stored in the browser; auto-lock locks the app after the set time; the correct key opens the app with the company name and AI ready; non-IT questions are sent with the help-desk-only rule; "remember me" and **Lock** work; there are no XSS holes in the chat or tools.

---

*MIT License · Built by Selorm Ahiabor, 2026*
