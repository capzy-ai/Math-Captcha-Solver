<div align="center">

<img src="https://capzy.ai/capzy-icon.png" alt="Capzy" width="96" />

# Math Captcha Solver

**Send an image of an arithmetic expression, get back the computed answer. Sub-second solves.**

[![Solve cost](https://img.shields.io/badge/from-%240.001%20%2F%20solve-%23ff5d2a)](https://capzy.ai/solvers)
[![Speed](https://img.shields.io/badge/avg%20solve-%3C1%20second-%2322c55e)](https://capzy.ai/solvers/math-captcha)
[![Uptime](https://img.shields.io/badge/uptime-99.9%25-%2322c55e)](https://capzy.ai/status)
[![License: MIT](https://img.shields.io/badge/license-MIT-%23ff5d2a)](LICENSE)

[Live Demo](https://capzy.ai/solvers/math-captcha/demo) ·
[Get Free $0.10 Credit](https://capzy.ai/auth/register) ·
[Dashboard](https://capzy.ai/dashboard) ·
[Full Docs](https://capzy.ai/docs) ·
[Pricing](https://capzy.ai/solvers)

</div>

---

## What this repo is

Copy-pasteable examples for solving **Math Captcha** through the
[Capzy](https://capzy.ai) HTTP API — no SDK required. Pure curl, Python,
and Node.js using the raw API. Easy to read, easy to port, easy to audit.

## What is Math Captcha?

A math captcha is an image of a small arithmetic expression — addition, subtraction, multiplication, or integer division of two or three small whole numbers (e.g. '7 + 2', 'twelve minus four', '6 × 3'). The user is expected to compute the result and type the number. Capzy reads the expression off the image and returns the computed answer plus the expression it read.

## Why Capzy

- **From $0.001 per solve.** Flat pricing — no tiers, no retainer, no monthly minimum.
- **<1 second average solve.** Production-grade speed.
- **Drop-in compatible.** `createTask` / `getTaskResult` protocol. If your code already speaks the standard solver shape, swap the host to `https://api.capzy.ai`.
- **$0.10 in real credits on sign-up.** No card. 100 free test solves.

## Pricing

| Task type | When to use | Cost / solve |
|-----------|-------------|-------------:|
| `MathCaptchaTask`               | Proxyless (Capzy supplies the IP) | **$0.001**   |

For consistency across the target site, use the proxy variant with the
**same proxy your session is already running through** — the solver
mints the token from that IP, so when you submit it back through the
same proxy everything looks consistent.

## 60-second quickstart

```bash
# 1. Sign up — gets you $0.10 in free credits (100 solves)
open https://capzy.ai/auth/register

# 2. Copy your API key from the dashboard
#    https://capzy.ai/dashboard/api-keys

# 3. Run any example
export CAPZY_KEY="capzy_..."
bash examples/curl/basic.sh
```

Minimal Python:

```python
import requests, time

KEY = "capzy_xxxxxxxxxxxxxxxxxxxxxxxx"

# 1) Create the task
created = requests.post("https://api.capzy.ai/createTask", json={
    "clientKey": KEY,
    "task": {
        "type": "MathCaptchaTask",
        "body": "/9j/4AAQSkZJRgABAQ..."
    },
}).json()
task_id = created["taskId"]

# 2) Poll until ready
while True:
    result = requests.post("https://api.capzy.ai/getTaskResult", json={
        "clientKey": KEY, "taskId": task_id,
    }).json()
    if result["status"] == "ready":
        break
    time.sleep(2)

print(result["solution"])
```

That's the whole protocol. The rest of this repo is just that, in every
language we could think of.

## Pick your language

| Language        | Example                                       |
|-----------------|-----------------------------------------------|
| **curl / bash** | [`examples/curl/basic.sh`](examples/curl/basic.sh)    |
| **Python**      | [`examples/python/basic.py`](examples/python/basic.py) |
| **Node.js**     | [`examples/nodejs/basic.js`](examples/nodejs/basic.js) |

See [`examples/README.md`](examples/README.md) for setup details.

## Request envelope

```json
{
  "clientKey": "capzy_xxxxxxxxxxxxxxxxxxxxxxxx",
  "task": {
    "type": "MathCaptchaTask",
    "body": "/9j/4AAQSkZJRgABAQ..."
  }
}
```

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `type` | `string` | yes | MathCaptchaTask |
| `body` | `string` | yes | Base64-encoded image (PNG, JPG, GIF, BMP) of the math expression. Max 600KB, 1000px per side. |

Full reference in [`docs/parameters.md`](docs/parameters.md).

## Response shape

When the task is ready (`status: "ready"`), `solution` contains:

| Field | Type | Notes |
|-------|------|-------|
| `text` | `string` | The computed numeric answer (e.g. '8') — submit this on the target site. |
| `expression` | `string` | The expression we read from the image, in standard form (e.g. '3 + 5'), so you can audit wrong answers. |

### How to use the result

Submit the `text` value (the computed answer) in whatever field the target site's math captcha expects.

## Features

- Handles + − × ÷ with two or three operands
- Reads symbol forms ('3 + 5') and word forms ('three plus five')
- No browser, no proxy — pure image-in, answer-out
- Typical solve under 1 second

## FAQ

**What kind of expressions does it handle?** Simple arithmetic with two or three small whole numbers — addition, subtraction, multiplication, and integer division. Both symbol forms ('3 + 5') and word forms ('three plus five').

**Why is this separate from Image-to-Text?** Image-to-Text returns the literal characters it sees. Math Captcha returns the computed answer the site expects, plus the expression it read so you can audit wrong answers.

**What if the answer isn't a whole number?** Math captchas in the wild always evaluate to a whole number. If we read an expression that doesn't evaluate cleanly we return ERROR_CAPTCHA_UNSOLVABLE rather than guess.

## What you'll need

- A Capzy API key — [sign up](https://capzy.ai/auth/register) (free, $0.10 credit).
- Network access to `https://api.capzy.ai`.

## Other captcha types

Capzy solves 25+ captcha types. Full catalog at
[capzy.ai/solvers](https://capzy.ai/solvers). Each type has its own
solver repo on [github.com/capzy-ai](https://github.com/capzy-ai).

## The Capzy platform

Capzy is web access infrastructure for modern automation. Beyond captcha solving:

| Product | What it does |
|---------|--------------|
| **[Solver API](https://capzy.ai/solvers)** | Solve 25+ captcha types through one HTTP API. |
| **[Cloud Browser](https://capzy.ai/browser)** | Real remote Chrome over CDP / WebSocket, billed per GB. |
| **[Fingerprint API](https://capzy.ai/fingerprints)** | Coherent, authentic browser fingerprints on demand. |
| **[Proxies API](https://capzy.ai/proxies)** | Global proxy egress with simple per-GB pricing. |
| **[Web Scraper API](https://capzy.ai/web-scraper)** | Fetch, render, bypass anti-bot, and extract in one call. |

One API key and one wallet balance across every product.

## Keywords

`math captcha solver`, `math captcha captcha solver`, `math captcha bypass`, `math captcha api`, `solve math captcha`, `math captcha solving service`, `captcha solver`, `captcha solving api`, `automated captcha solver`, `captcha bypass api`

## License

[MIT](LICENSE).

---

<div align="center">

**[Sign up for free credits →](https://capzy.ai/auth/register)**

Built by [Capzy](https://capzy.ai). Issues + PRs welcome.

</div>
