# Buzz Custom Question Sandbox

A diagnostic page for finding out **how Agilix Buzz loads, talks to, and stores responses for Type C (Custom) assessment questions**. It is a proof of concept and protocol-discovery tool, **not** the screenshot response component.

- Live URL (after deploy): <https://print.mycode.run/buzz/sandbox/>
- Protocol findings: [PROTOCOL.md](PROTOCOL.md)
- Results to fill in: [TESTING.md](TESTING.md)

## What the page does

| Panel | Purpose |
|---|---|
| **Environment** | Hosting mode (standalone, iframe, or injected into a host page), parent/top access, ancestor origins, referrer origin, URL parameter names, browser capabilities, any legacy `CQ` API, and non-standard globals. Unknown values are labelled *unknown*. |
| **Test response** | Text area (default `Hello from Buzz!`) with **Prepare**, **Submit / update**, **Clear editor** and **Load restored response**. *Prepare* only computes size and SHA-256. It never sends anything. |
| **Payload capacity tester** | Deterministic pseudo-random ASCII payloads from 1 KiB to 2 MiB, showing characters, UTF-8 bytes, SHA-256, generation time, submission status and restored status. *Compare restored response* detects exact matches, truncation, line-ending changes, whitespace trimming and HTML-entity encoding. |
| **Outgoing probes** | Manual buttons only: the documented `ResetIdle` message, and `CQ.getInfo()` if a `CQ` object exists. |
| **Event monitor** | Timestamped log of messages (origin, sender, type, keys, structure, approximate size, sanitized preview), errors, unhandled rejections, lifecycle events, response changes and payload results. Pause/resume, copy, JSON export, clear. |

### Adapters (how "submit" behaves)

The UI talks to an internal `QuestionAdapter`. This is **our** abstraction, not a Buzz API.

| Adapter | When it's chosen | Submit does |
|---|---|---|
| `standalone-simulated` | Not embedded | Keeps the response **in page memory only**, clearly marked SIMULATED. It is lost on reload. No localStorage or IndexedDB, so nothing can be mistaken for Buzz persistence. |
| `embedded-observer` | In an iframe, or injected into a page, with no known API | **Disabled.** No Buzz submission protocol is verified, so the page only listens. |
| `cq-api` | A `window.CQ` object (legacy BrainHoney custom-question API) is visible in this window or a same-origin parent | Calls `CQ.setAnswer(questionId, text)` **only when you press the button**. Persistence still has to be confirmed by reloading. |

### Privacy and safety

- No backend, analytics, cookies, external scripts, fonts or storage. One self-contained HTML file.
- Messages are sent only from the **Outgoing probes** buttons.
- Logs and exports redact keys such as `token`, `auth`, `session`, `email`, `firstName`, `userId`, plus JWT-like strings, email addresses, long tokens and URL query values. Full payloads are never written to the log.
- It never tries to get around the same-origin policy. Cross-origin parents are reported as "restricted".
- Use synthetic data only. Do not type real student information into the response box.

## Deployment

The repo deploys `dist/` to GitHub Pages from `main` (`.github/workflows/deploy.yml`). Vite copies everything under `public/` into `dist/` unchanged, so:

```
public/buzz/sandbox/index.html  →  https://print.mycode.run/buzz/sandbox/
public/buzz/sandbox/*.md        →  https://print.mycode.run/buzz/sandbox/*.md  (public)
```

There is no build step for the sandbox, and it doesn't touch the PPR or TraceLift code. Merge to `main` and the existing workflow publishes it.

Local preview:

```bash
npm run dev                     # then open http://localhost:3000/buzz/sandbox/index.html
# or, with no tooling at all:
cd public && python3 -m http.server 8000   # http://localhost:8000/buzz/sandbox/
```

To test a cross-origin iframe locally, serve a small parent page from a second port (for example `localhost:8001`) that iframes `http://127.0.0.1:8000/buzz/sandbox/?instance=1`. `localhost` and `127.0.0.1` count as different origins.

### URL parameters

| Parameter | Meaning |
|---|---|
| `instance` | Instance label shown in the header and used as the default payload seed. |
| `mode` | Free-form mode label (e.g. `Diagnostic`). Display only. |
| `maxImages` | Integer, shown in the configuration. Unused until the screenshot component exists. |
| `qid` | Question id to pass to `CQ.setAnswer` if a `CQ` API is found. |
| `readonly=1` | **Standalone simulation only.** Pretends to be in read-only review mode. |
| `theme=dark\|light` | Forces a color theme. |

Only the parameters listed above are ever displayed with their values. The values of any other parameters are redacted.

## Example Buzz question definitions

> **Status: unverified.** `Type: C` and the `Custom:` URL line are documented by Agilix. The `a. {…}` answer line comes from the original proposal. Agilix does not document how answer lines apply to Type C, so treat it as an experiment (Test 2). **URL parameters are the only configuration channel we can be sure the sandbox can read**, and only if Buzz loads the page in an iframe.

```text
Type: C
Label: a
Custom: https://print.mycode.run/buzz/sandbox/?instance=1&mode=Diagnostic&maxImages=1
1) Enter a test response.
a. {MaxImages: 1, Mode: Diagnostic}

Type: C
Label: b
Custom: https://print.mycode.run/buzz/sandbox/?instance=2&mode=Diagnostic&maxImages=3
2) Enter a different test response.
a. {MaxImages: 3, Mode: Diagnostic}
```

Variants worth trying if the first form does not load (record each in TESTING.md):

1. Same definitions **without** the `a.` line.
2. A plain Essay question in the same assessment as a control, to confirm the assessment itself saves and submits.
3. If you have API access: `GetQuestion` on the created question, to see how the text editor turned `Custom:` and `a.` into `customurl`, `interaction.data` and `answer`. Export only the question XML, never student data.

Other configuration channels to investigate: question variables (the text editor mentions variables for question data), `interaction.data` set through `PutQuestions`, and the `<custom>` definition itself (legacy model). See [PROTOCOL.md §6](PROTOCOL.md#6-open-questions).

## Testing procedure (summary)

Full matrix and recording sheets: [TESTING.md](TESTING.md).

1. **Test 0, protocol observation (do this first).** In Buzz, open DevTools (F12) **before** opening the assessment. Network tab → filter `mycode.run` → *Preserve log*. In the **Buzz page's** console run `window.logCustomMessages = true`. Open the assessment and record:
   - whether any request reaches `print.mycode.run`, and its **type** (document / xhr / fetch), **method** (GET/POST) and **status**;
   - what Buzz shows for the question (the sandbox, raw text, an error, or nothing);
   - any console output from Buzz.

   This answers [PROTOCOL.md §4](PROTOCOL.md#4-how-might-buzz-load-the-custom-url-main-open-question). If you see **no** browser request and the question fails, Buzz is probably fetching from its server (legacy POST model), which GitHub Pages rejects with 405.
2. If the sandbox renders, read the **Environment** panel (hosting mode, ancestor origins, CQ API, non-standard globals) and **Export JSON**. If the download is blocked inside the frame, copy the JSON from the text box that appears.
3. Work through Tests 1–16 in TESTING.md. Use a test student account for student-side tests.
4. Payload tests only make sense once a real submission path exists (the `cq-api` adapter, or a future one). Until then, record "not possible: no submission channel".

## Files

| File | Purpose |
|---|---|
| `index.html` | The diagnostic application. Self-contained: inline CSS and JavaScript, no dependencies. |
| `README.md` | This file. |
| `PROTOCOL.md` | Documented behavior, verified observations, hypotheses and open questions. |
| `TESTING.md` | Test matrix and payload-capacity recording sheet. |
