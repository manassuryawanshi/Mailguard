<a href="https://mailguardai.vercel.app"><img src="docs/cover.svg" width="100%" alt="MailGuard reads your email like a suspicious friend"></a>

### Paste in an email. MailGuard tells you if it's a scam, and shows you why.

It marks the fake link, the false hurry and the borrowed brand name right on the message, so you learn to spot the next one yourself.

**[Try it in your browser](https://mailguardai.vercel.app)** · [See it in my portfolio](https://manassuryawanshi.vercel.app/#mail-1)

The first check can take up to 30 seconds while the server wakes up.

<img src="docs/how.svg" width="100%" alt="Paste an email, check it for eight kinds of red flag, get a score from 0 to 100, learn why">

## What it catches

| Red flag | For example |
| --- | --- |
| Borrowed brands | A "Netflix" email whose link isn't on netflix.com |
| Payment scams | "Update your billing" |
| Money requests | Wire transfers, gift cards, crypto |
| False hurry | "Within 24 hours", "final notice" |
| Password theft | "Verify your account" |
| Risky links | Raw IP addresses, no HTTPS, lookalike login domains |
| Risky files | .exe, .scr, .bat, .vbs, .zip, .rar |
| Cold greetings | "Dear customer" |

Each one adds to the score. 40 and up is suspicious, 75 and up is phishing.

<img src="src/assets/threat_inspector.png" width="100%" alt="MailGuard explaining the red flags in an email">

## How it's built

React and Vite in front, a small FastAPI service in Python behind. The checks are plain, readable rules in [`backend/main.py`](backend/main.py), so every verdict can be explained. The service keeps no copy of your email.

<details>
<summary><b>Run it yourself</b></summary>

```bash
git clone https://github.com/manassuryawanshi/Mailguard.git
cd Mailguard

# The checker, on port 8000
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# The site, in a second terminal, from the project folder
npm install
npm run dev
```

Send `POST /api/analyze` a body of `{"text": "..."}` and it returns the `score`, the `category` and a list of `findings`.

</details>

---

Designed and built by [Manas Suryawanshi](https://manassuryawanshi.vercel.app/) with a team of four.
