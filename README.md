# HSE Toolkit — free, offline HSE management in one file

A single-file safety management toolkit for HSE officers, engineers and managers: observations, incidents, inspections, risk assessments, training, PPE, certificates, permits, man-hours, activities, chemicals and mock drills — with one action tracker that pulls every open action into a single list.

No account, no subscription, no ads, no tracking. Your records stay on your own device.

## Try it in the browser

**https://abdulbasit136.github.io/hse-toolkit/**

Opens straight into a working copy filled with sample data (fictional company and records) so you can see every screen before you start your own. Nothing to install.

Your own records are saved in your browser on that device. Use **Settings → Export backup (JSON)** before switching devices or clearing browser data.

## Android app

Download the APK from the [Releases page](../../releases/latest) and install it (allow install from unknown sources when Android asks). It works fully offline and remembers your records. Print/PDF uses the Android print dialog; Excel, CSV and Word files save to `Downloads/HSE Toolkit`.

The app starts empty — use the demo file above if you want to explore with sample data first.

## Make it yours

The browser demo opens with sample data so every screen has something in it. To replace it with your own company and records:

1. Open the toolkit (the browser page or the app).
2. **Settings & Data → Reset everything → Download backup & reset.** This clears the sample records, the projects and the profile on that device. A JSON backup downloads first, in case you want the samples back.
3. **Before you reload the page**, fill in your name, job title, company and default site at the top of Settings & Data and press Save. (If you reload with nothing saved, the demo samples load again - that is what keeps the demo useful to the next person.)
4. **Projects & sites**: add your own projects or sites, one per line. Every record can then be tagged to one, and the project switcher filters the whole app.
5. Start entering records: **Observations → + New observation**, or just tell the assistant "add observation blocked exit at Gate 3".
6. **Settings & Data → Export backup (JSON)** now and then, and keep that file somewhere safe. Nothing is uploaded anywhere.

Want to skip the sample data entirely? The Android app starts empty. For the browser, download the app's page from this repository and open it in Chrome - the file in `index.html` is the demo, and the same toolkit with no sample data is what the app ships.

## Connect your own AI key (optional)

The app works fully without any key. A key only adds free-form answers and voice-style requests.

1. **Settings & Data → Your own AI key.**
2. **Provider:** choose *Google AI Studio (free key)* or *OpenAI-compatible*.
3. **Google AI Studio:** open https://aistudio.google.com/apikey, press *Create API key*, paste it. Leave the model as it is. This is the easiest free option.
4. **OpenAI-compatible:** paste the provider's base URL, its key and the exact model name from that provider's models page. Examples of base URLs: OpenAI `https://api.openai.com/v1`, OpenRouter `https://openrouter.ai/api/v1`, Groq `https://api.groq.com/openai/v1`. OpenRouter and Groq have free tiers.
5. Press **Save AI settings**, then **Test connection**. The message tells you which provider was tested.

The key stays on the device, is only used when you ask the assistant something, and is left out of every backup file. If the provider is busy the app waits and tries again, then falls back to a lighter model on Google, and if nothing answers it runs your sentence as a normal offline command.

## What is inside

- **Safety observations** — photos, closeout photos, due dates, overdue tracking
- **Incident / injury log** — type, body part, lost days, root cause, lessons learned
- **Inspections** — 12 ready checklists with pass/fail per item
- **Risk assessment** — likelihood × severity before and after controls
- **Training and toolbox talks** — 20 ready topics, attendance, duration
- **PPE issue register** — item, size, replacement due
- **Certificates and AMC** — expiry tracking with alerts
- **Permit to work** — conditions, validity, status
- **Man-hours** — automatic LTIFR, LTISR, TRIFR and AFR
- **HSE activities, chemical register with SDS, mock drills**
- **Dashboard** — KPI against your own targets, charts, and what needs attention today
- **Export** — Excel (with an analysis sheet), CSV, Word and print/PDF
- **Assistant** — run the app from a sentence, in English or Roman Urdu, by typing or by voice. Connect your own AI key and it also answers in plain language and carries out what you ask (add, close, delete, export, switch project) with a confirmation before anything destructive. Any provider works: a free Google AI Studio key, or any OpenAI-compatible service (OpenAI, OpenRouter, Groq) with its base URL and model name.
- **Alerts** — overdue closeouts, expiring certificates, open high risks, planned drills

Works on a phone or a laptop. One HTML file: keep it anywhere and it keeps working.

## Report an issue

Something not working? Open an issue here: https://github.com/abdulbasit136/hse-toolkit/issues/new

Please include:

- **The exact error line from the assistant.** When a request fails, the app shows how long it waited and the underlying error, for example "no reply from the AI service in 25 seconds" or "Software caused connection abort after 3.2s". Copy that line as it appears - it says which half failed.
- **What you typed**, word for word, and what you expected to happen.
- **Your phone model and Android version** (Settings → About phone), or your browser and version if you use the file on a laptop.
- **Whether you use an AI key**, and which key format it is (AIza… or AQ.…). Never paste the key itself.
- A screenshot if the problem is on screen.

Records are not on any server, so please do not send your backup file unless you are happy to share those records publicly.

## Credits

A Project Of Abdul Basit

Free for the HSE community. If it helps you on site, pass it on.
