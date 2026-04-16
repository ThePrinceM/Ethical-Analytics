# Advanced Ethical Analytics

A privacy-first web analytics system built in Python that collects aggregate visitor metrics **without storing personally identifiable information (PII)**. It combines IP anonymization, HMAC-based visitor fingerprinting, and **Differential Privacy (DP)** to produce statistically useful — but individually unidentifiable — reports.

---

## Features

- **IP Truncation** — Redacts the last octet of IPv4 addresses and trailing groups of IPv6 addresses before any processing.
- **HMAC Visitor IDs** — Generates pseudonymous visitor identifiers using a keyed HMAC (SHA-256) with a rotating daily salt, resistant to dictionary attacks.
- **Referrer Scrubbing** — Strips sensitive query parameters (e.g. `reset_token`, `auth`) from referrer URLs, keeping only the scheme, host, and path.
- **Differential Privacy** — Applies Laplace noise to all aggregate counts, controlled by a configurable privacy budget `ε` (epsilon).
- **Bot Detection** — Flags requests from known bot user agents and excludes them from clean reporting.

---

## Privacy Model

This system is designed around the principle that **no raw user data should be recoverable** from stored logs.

| Technique | Purpose |
|---|---|
| IP truncation | Prevents geolocation to individual level |
| HMAC + daily salt | Pseudonymous IDs that rotate daily and can't be reversed |
| Referrer scrubbing | Removes tokens/credentials leaked via URL |
| Laplace noise (DP) | Ensures no single user's presence/absence is detectable in reports |

### Privacy Budget (`ε`)

The `epsilon` parameter controls the trade-off between **privacy** and **accuracy**:

- **Lower `ε`** (e.g. `0.1`) → more noise, stronger privacy guarantees.
- **Higher `ε`** (e.g. `1.0`) → less noise, more accurate counts.

A value of `ε=0.5` is used in the example as a balanced default.

---

## Installation

```bash
pip install pandas numpy
```

No external analytics dependencies required.

---

## Usage

```python
from analytics import AdvancedEthicalAnalytics
import json

# Initialise with your chosen privacy budget
tracker = AdvancedEthicalAnalytics(epsilon=0.5)

# Ingest events (e.g. from a web server or pixel endpoint)
tracker.ingest_event(
    ip="192.168.1.50",
    user_agent="Mozilla/5.0",
    path="/home",
    referrer="https://google.com/search?q=example"
)

# Retrieve a DP-protected aggregate report
report = tracker.get_aggregate_metrics()
print(json.dumps(report, indent=2))
```

### Example Output

```json
{
  "Total Unique Visitors (DP)": 2,
  "Page Views (DP)": {
    "/docs": 3,
    "/home": 12
  },
  "Privacy Note": "Data obfuscated with ε=0.5"
}
```

---

## API Reference

### `AdvancedEthicalAnalytics(epsilon=0.1)`
Initialises the tracker. Generates a fresh secret key and daily salt on each instantiation.

### `.ingest_event(ip, user_agent, path, referrer=None)`
Processes a single page view event. Anonymizes and stores it internally.

| Parameter | Type | Description |
|---|---|---|
| `ip` | `str` | Visitor IP (IPv4 or IPv6) |
| `user_agent` | `str` | Browser or bot user agent string |
| `path` | `str` | URL path visited (e.g. `/home`) |
| `referrer` | `str \| None` | Referring URL, optional |

### `.get_aggregate_metrics()`
Returns a dictionary of DP-protected aggregate statistics.

---

## Limitations & Considerations

- **In-memory only** — Logs are stored in a Python list. For production use, persist to a database and ensure the secret key and daily salt are stored securely (e.g. via environment variables or a secrets manager).
- **Daily salt rotation** — Currently the salt is generated at instantiation. A production implementation should rotate it on a true 24-hour schedule.
- **DP noise is stochastic** — Reports will differ slightly on each run. This is expected and intentional.
- **Not a replacement for legal compliance** — This system aids GDPR/CCPA-friendly design but does not constitute legal advice or guarantee compliance.

