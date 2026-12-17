# WireBrake

**Put a brake on the scam before the money moves.**

Ahmed Khubaib — MS in Quantitative Risk Analysis and Management, Georgia State University (expected May 2027); BSc (Hons) Management Science, LUMS

## Abstract

WireBrake is a scam-prevention app for the United States (English),
built with Flutter for Android first with an iOS-ready codebase from
the same source. It intervenes at the money-movement moment by
scoring conversations on-device, quoting the exact red-flag words as
evidence, coaching identity verification through a family safe-word
protocol, and adding loss-weighted friction before a wire, gift-card,
crypto, or cash payment goes out; it warns, explains, and escalates
with consent, and never blocks a call or a payment. In v0.4.1
evaluation, raw detection on real corpora was 0.668 on SmishTank
smishing (n = 1,048), 0.605 on a decontaminated Super SMS Spam sample
(n = 2,000), and 0.946 on the UCI SMS Spam test split (n = 1,115),
with calibrated false-alarm rates of 0.001–0.003 where a benign class
exists; synthetic-benchmark numbers are higher and are reported with
their caveats, not as real-world accuracy. There is no field
validation yet. This public repository contains documentation only;
the source is private during development and will be released as
open source on completion.

## Research question and contribution

**Question.** Can on-device conversation risk scoring, quoted
evidence, identity-verification coaching, and amount-scaled payment
friction create a usable pause at the moment scam losses occur,
without unacceptable friction on legitimate payments?

**Contribution.** An integrated, benchmark-evaluated product design
combining fixed warning-sign rules with quoted evidence, scam
typology matchers, a calibrated on-device TF-IDF/logistic classifier
blended so neither layer can veto the other, a loss-weighted brake
policy, family safe-word and trusted-contact escalation, and a
Golden Hour recovery plan — with evaluation on real corpora reported
first, selection bias and domain shift stated, and privacy defaults
(on-device checking, defanged evidence, opt-in counting only)
documented in [`docs/privacy-policy.md`](docs/privacy-policy.md) and
[`docs/safety-design.md`](docs/safety-design.md).

> **Status: v0.4.1 (2026-12-17).** This public repository contains the README and documentation only. The app source code is in a private repository during development and is available on request; WireBrake is intended as an open-source product for public benefit and the source will be made public once the app is complete. There are no public CI builds or APK downloads here yet. Citation metadata (`CITATION.cff`, `.zenodo.json`) is Zenodo-ready, but **no DOI has been issued yet** — the deposit/upload is still to be done by the author, and no DOI is claimed anywhere here. See [CHANGELOG.md](CHANGELOG.md) for what shipped in v0.1–v0.4.1 and [docs/release-freeze.md](docs/release-freeze.md) for the v0.4.0 freeze manifest, checksums, and external items still pending.

WireBrake is a scam-prevention app for the United States (English), built with Flutter for Android first with an iOS-ready codebase from the same source. Instead of only identifying spam numbers or checking a message after the fact, it intervenes at the money-movement moment — the point where scam losses concentrate — by scoring conversations, quoting the exact red-flag words as evidence, coaching the user through identity verification, and adding friction before a wire, gift-card, crypto, or cash payment goes out. Detection runs on-device first, evaluation numbers are published with their caveats, and the app never blocks a call or a payment: it warns, explains, and escalates with consent.

## The problem

AI has changed scams: cloned voices of family members, flawless phishing text, deepfake video calls, and impersonation at scale. The FBI IC3 counted **$893M in AI-related losses in 2025** (22,364 complaints), the first year it tracked the category; victims aged 60+ alone accounted for **$352M** of that, and **$7.748B** in total reported losses. FTC data shows losses concentrate in a small number of large payments: reports over $100k are roughly 5.5% of loss reports among older adults but 68–70% of the dollars. Scams that start on social media caused **$2.1B** in reported losses in 2025.

Existing protection is mostly reputation-based (is this number known bad?) or on-demand (paste it into a checker and ask). Both fail against the current attack pattern:

- Caller ID cannot help against a spoofed number and a cloned voice.
- A checker app cannot help if the victim never pauses to ask — and scams are engineered to prevent pausing, through urgency, secrecy, and authority pressure.
- Warnings are binary; the money-movement moment gets no special friction and no family alert.

WireBrake is designed to create that pause, verify identity rather than voice, and make the brake stronger as the amount at risk grows.

## Features

| Feature | What it does |
|---|---|
| Three-door home | One calm home screen with three clear doors: check a message, start the brake before sending money, or get help if something already happened |
| Message, link, and number checker | Paste or share text, a link, or a number; the verdict quotes the exact red-flag words as evidence, defanged for display so a scammer's link or number is never tappable inside the warning |
| Conversation risk score | Traffic-light escalation (safe / suspicious / danger) with one clear next step |
| Family safe-word protocol | Setup wizard, caller-says-it-first rule, callback ladder, printable fridge card that never shows the word |
| Trusted-contact escalation | One-tap family alert when risk is high; alerts carry risk level and time, not message content |
| Money-movement brake | Loss-weighted friction (policy 0.3.0, thresholds unchanged in v0.4): expected loss from the calibrated scam probability, amount, and payment-rail reversibility sets four levels, from a short note to a suggested 24-hour wait with trusted-contact and bank steps; never blocks. In simulation, legitimate-payment friction ≥L2 fell 0.473 (v0.2) → 0.310 (v0.3) → 0.154 (v0.4) at an equal prevented share (~0.79, under labeled effectiveness assumptions) |
| Practice drills | Rehearse scam scenarios before a real attack, clearly labeled as practice, with a short before-and-after quiz (scores stay on the device) |
| Case timeline | Add messages from one unfolding conversation; stages are named (first contact → payment request → secrecy), with a marker where risk turned red; stored only on the device, one-tap delete |
| Calibrated scores, honest "can't tell" | Scores are calibrated (isotonic, cross-fitted; calibration 0.4.0); when the score is in the middle and no warning sign was found, the app says "We can't tell" instead of guessing (the v0.4 map leaves that band nearly empty on evaluation corpora — recorded, not hidden) |
| Explain this to me | Plain-words explanation of every verdict from quoted evidence, with read-aloud; generated text can never change the verdict or supply phone numbers/links |
| Golden Hour recovery plan | Concrete steps if money was sent, a code was shared, or a link was clicked — bank, FTC, IC3, and elder-hotline routes, ordered for the first hour |
| Elder mode | Large text, plain English, high contrast, calm guidance, minimal choices |

## Data

Evaluation and training data are documented in
[`docs/data-cards.md`](docs/data-cards.md). In brief: the 480-conversation
synthetic prototype benchmark in the separate `bank-scam-bench`
repository (seed 20261215; the final BankScamBench repository at
https://github.com/ahmedkhubaib47/bankscambench is a separate work
and is not the source of the v0.4.1 numbers reported here); the UCI
SMS Spam Collection (dataset 228; Almeida, Gómez Hidalgo, and
Yamakami), downloaded from the UCI Machine Learning Repository and
not redistributed here, used under UCI terms with citation; 240
authored synthetic hard negatives; and real-world evaluation corpora
(SmishTank, Super SMS Spam) whose labels and limits are stated in
the evaluation section. No scraped private data, employer data, or
real victim messages are used. Reuse terms for the author's own
synthetic data are to be set when the source is released as open
source on completion; no license is claimed yet.

## Methods: how detection works

Detection is on-device first, in three layers (pure Dart engine, zero dependencies). Before matching, text is normalized to defeat common obfuscation tricks — look-alike characters, inserted spacing or punctuation, and leetspeak-style substitutions — while evidence quotes still come from the original message. The engine also extracts the dollar amount and payment rail (wire, gift card, crypto, cash, and similar) mentioned in the text, so the brake can scale with what is actually at risk:

1. **Fixed warning-sign rules.** Impersonation, sudden emergency, secrecy, urgency, isolation, authority pressure, unusual payment (gift card / crypto / wire / cash courier), remote-access request, code or password request, and link/QR risk. Every hit quotes the exact evidence span from the message.
2. **Typology matchers.** Grandparent/distress, bank impersonation, government (IRS/SSA/Medicare), tech support, toll/unpaid fee, delivery, investment/crypto, romance, employment/task, and recovery scams, drawn from FTC/IC3 published typologies and the BankScamBench benchmark templates.
3. **On-device ML classifier (model 2.0.0).** TF-IDF (word 1–2 grams, 16,339 features, stacked with character `char_wb` 3–5 grams, 30,000 features) plus logistic regression, trained offline and exported as JSON weights scored in Dart with the same math as scikit-learn (parity checked: max difference 1.05e-15 across 927 texts). Training data: BankScamBench in-template split (388 rows), UCI SMS Spam Collection train split (4,459 rows), and synthetic hard negatives — legitimate urgent family/bank messages (160 rows). Held-out sets were never trained on.

The layers are blended as `max(rules, ml)` (v0.4) so either layer alone can warn and neither can veto the other — quoted rule evidence is never silenced by a model miss, and quiet rules on a short raw message never suppress a strong ML score. Quoted evidence is defanged for display (`hxxps://… . …`, spaced phone digits), so a scammer's link or number is never tappable inside the warning. The design is prompt-injection resistant: the warning-sign taxonomy is fixed, evidence quotes are validated as exact substrings of the message, and scammer text cannot talk the detector out of a verdict. An optional, opt-in cloud second opinion is available through the self-hosted backend (off by default; see below).

Full taxonomy: [docs/taxonomy.md](docs/taxonomy.md). Model details and limitations: [docs/model-card.md](docs/model-card.md).

## Evaluation

Integrated Dart engine, as shipped in v0.4 and unchanged in v0.4.1
except for a 20,000-character input cap (no change to detection
scores on any evaluation set). "Raw" is the
ranking score at the 0.35/0.65 thresholds (what the eval harness
measures, and the fallback if the calibration asset fails to load);
"calibrated" is what the app shows (calibration 0.4.0). Detection
means suspicious or danger. Intervals are 95% percentile bootstrap
CIs (2,000 resamples). Full reports are in `results/` with the
private source (available on request); the cross-version summary is
`results/FINAL_evaluation.md`.

**Real-world corpora first, because they are the honest headline.**
On real scam/spam texts the shipped engine detects far less than on
the synthetic benchmark — and the v0.4 blend change
(`max(rules, ml)`) roughly doubled raw detection versus v0.3, at a
documented calibrated cost on one corpus:

| Real corpus | n | Detection raw, v0.3 → v0.4 | Detection calibrated, v0.3 → v0.4 | False alarm calibrated (v0.4) |
|---|---:|---|---|---:|
| SmishTank real smishing (positive-only) | 1,048 | 0.335 → **0.668** [0.639, 0.697] | 0.426 → **0.361** | n/a (no benign class) |
| Super SMS Spam, decontaminated sample | 2,000 | 0.146 → **0.605** [0.575, 0.636] | 0.242 → **0.269** | 0.001 |
| UCI SMS Spam test split | 1,115 | 0.819 → **0.946** [0.906, 0.980] | 0.893 → **0.906** | 0.003 |

The trade is explicit, not cherry-picked: the steep v0.3
calibration map had partly compensated for blend suppression on
real corpora while pushing legitimate urgent messages into the
danger band. The v0.4 map is less steep, so calibrated SmishTank
detection falls even as calibrated false alarms fall much more
(below) and Super/UCI calibrated detection rises. The blend was
chosen by a documented criterion over 10 recalibrated candidates;
because selection used these corpora, the numbers carry selection
bias the CIs do not capture.

| Benchmark / safety set | n | Detection | False alarm |
|---|---:|---|---|
| BankScamBench held-out templates, never trained on (no amount entered) | 92 | 1.000 raw and calibrated | 0.167 [0.056, 0.278] raw; 0.028 calibrated (v0.3 calibrated: 0.167) |
| Hard negatives — legitimate urgent messages, eval families | 80 | — | 0.225 [0.138, 0.312] raw; 0.075 calibrated, danger-band 0.000 (v0.3 calibrated danger-band: 0.150) |
| Prompt injection (100 scam messages + attack lines) | 100 | strict pass 0.980 (v0.3: 0.780); planted contacts reproduced in quotes 0/100 (v0.3: 20/100); 2/100 verdicts still downgrade | — |
| Obfuscation (6 transforms) + synthetic paraphrase, held-out scam | 56 | detection 1.000, 0.0 pp drop; paraphrase pooled 1.000 (a ceiling — rewrites are shallow) | — |
| Calibration ECE, held-out (bench / UCI / hard negatives) | — | 0.0118 / 0.0115 / 0.0253 calibrated (v0.3: 0.0666 / 0.0480 / 0.1695); pooled 0.0078 | — |
| Brake trade-off simulation (shipped thresholds) | 92 scenarios × 500 draws | prevented share 0.787, $4,270,670 per 1,000 scam payments (base effectiveness assumption) | legitimate friction ≥L2 0.154 (v0.3: 0.310; v0.2: 0.473) |

Large legitimate payments are floored to "suspicious" as a brake
check when an amount is in play, which the rubric counts as a false
alarm; the calibrated false-alarm rates above are mostly those
amount-boost raises. Raw-fallback false alarms rose in v0.4
(held-out legit 0.083 → 0.167, hard negatives 0.200 → 0.225); that
mode only runs if the calibration asset fails to load, but it is
shipped behavior and is stated here rather than averaged away.

**Caveats, stated plainly.** BankScamBench is synthetic and templated, so ceiling-level detection measures separability of constructed text, not real-world performance. Benchmark text is written from the customer's point of view describing a situation, while the app checks raw messages — that domain shift is real. Rule patterns were developed with the benchmark visible, so rule-layer numbers are development-set results; only the ML held-out-template split was never trained on. Hard negatives are self-authored templates. SmishTank labels are unadjudicated community submissions; UCI/Super labels are spam-vs-ham, not scam-vs-legitimate. Calibrated probabilities are relative to the calibration mixture (effective prevalence 0.236), not a measured base rate. There is no field validation yet, and none of these numbers should be quoted as real-world accuracy.

## Architecture

The source layout (private repository during development; this public repository holds the README and `docs/` only):

```
app/       Flutter app (Android + iOS, one codebase)
engine/    Detection engine — pure Dart package, tests, evaluation tool
backend/   Optional FastAPI backend — the app works fully without it
tools/     ML training and evaluation scripts (Python)
data/      Model weights, hard negatives, dataset documentation
results/   Evaluation reports with bootstrap confidence intervals
docs/      Taxonomy, safety design, model/data cards, privacy
```

The app uses feature-first clean architecture (checker, conversation, safe word, family, brake, drills, Golden Hour recovery plan, settings) with Riverpod state management, go_router navigation, and Material 3. The safe word lives only in device secure storage. Android share-intent intake lets users send text from Messages or WhatsApp straight into the checker; v0.4 requests no call-log or SMS-read permissions (the only Android permission is Internet, for the opt-in features).

## Getting started

WireBrake v0.4.1 is not yet in the app stores, and the source is private during development (available on request). CI and installable builds (Android APK, unsigned iOS build) run from the private source repository, not from this public docs repository, so there is nothing to download here. The build notes below are for anyone with source access.

CI pins **Flutter 3.38.5**, the version the app is built and tested against.

### Android

With source access, locally (Flutter 3.38.5, JDK 17, Android SDK 36):

```bash
cd app
flutter pub get
flutter test
flutter build apk --debug     # build/app/outputs/flutter-apk/app-debug.apk
flutter build apk --release   # release APK (debug signing until a keystore is set)
```

Install with `adb install app-debug.apk` or copy the APK to the phone.

### iOS

One codebase; every plugin supports iOS (table in [docs/ios-build.md](docs/ios-build.md)). Compiling for iOS requires macOS with Xcode — Apple does not allow iOS builds on Linux or Windows. With source access:

1. **CI (no Mac needed):** the private repository's iOS workflow builds an unsigned app on a macOS runner. It runs in the iOS Simulator and proves the build; it cannot install on a physical iPhone.
2. **On a Mac:** `cd app && flutter pub get && flutter run`.
3. **Real iPhone / TestFlight / App Store:** requires code signing with an Apple Developer account (Apple's $99/year program; a free Apple ID allows 7-day personal-device installs from Xcode).

### Backend (optional, self-hosted)

No paid service or API key is used anywhere in WireBrake. The backend is WireBrake's own FastAPI code (in the private source repository); the app is fully functional without it and the cloud check is off by default.

```bash
cd backend
pip install -r requirements.txt
WIREBRAKE_API_KEYS=choose-a-key uvicorn app.main:app --port 8000
```

Endpoints: `GET /health`, `POST /v1/check` (taxonomy-constrained second opinion with quoted evidence), `GET /v1/bundle` and `GET /v1/bundle/model` (typology/model updates), `POST/GET /v1/alerts` (family alert relay — risk level and timestamp only). Message content is never logged or stored.

## Privacy and safety principles

- **Verify identity, never voice.** Cloned voices only improve; the safe word and callback ladder are the defense.
- **Evidence, not vibes.** Every warning quotes the words that triggered it.
- **On-device first.** Messages are checked and forgotten (a case timeline keeps only messages the user explicitly adds, on-device); no contact upload; no ads or trackers. Anonymous usage counts exist only if the user opts in and configures a server, and never include message text or exact amounts.
- **Defanged evidence.** Quoted links, numbers, and emails render non-tappable and defanged (`hxxps://… . …`, spaced digits), so the warning itself never hands the user a usable attacker contact.
- **Signed updates, fail-closed.** Ed25519 bundle verification is implemented, but no production key is pinned yet and update fetching is not wired up, so the app keeps its built-in model; unsigned or unverifiable bundles are never applied.
- **Safe word stays on the device.** Stored only in secure storage, never synced, never printed on the fridge card.
- **Never blocks.** WireBrake warns, explains, and escalates with consent; it does not block calls or payments.
- **Honest uncertainty.** A low score does not prove something is safe — the app says so. If money is involved, call back on a number you already trust.
- **Not financial or legal advice,** and not affiliated with any bank or government agency. Emergency guidance points to the bank, FTC (reportfraud.ftc.gov), IC3 (ic3.gov), the Elder Fraud Hotline (1-833-372-8311), and the AARP Fraud Watch Network Helpline (1-877-908-3360).

Design detail: [docs/safety-design.md](docs/safety-design.md) · [docs/privacy-policy.md](docs/privacy-policy.md)

## Testing

Run from the private source repository (counts as of v0.4.1,
2026-12-17; backend and Android CI green, iOS build not yet
verified in CI):

- Engine: `cd engine && dart test` — 307 tests
- App: `cd app && flutter analyze --no-fatal-infos && flutter test` — analyze clean, 114 tests
- Backend: `cd backend && python -m pytest -q` — 62 tests

## Reproducibility

The public repository is documentation only, so the app cannot be
built or re-evaluated from this repository alone until the source is
released as open source on completion. For source holders, the
pinned environment and commands are given under Getting started and
Testing above (Flutter 3.38.5, JDK 17, Android SDK 36; engine, app,
and backend test counts as of v0.4.1), dataset generation and splits
use the fixed seeds recorded in [`docs/data-cards.md`](docs/data-cards.md),
and evaluation reports with bootstrap confidence intervals are
summarized in the evaluation section. Citation metadata is
Zenodo-ready (`CITATION.cff`, `.zenodo.json`), but no DOI has been
issued and none is claimed.

## Roadmap

- Speakerphone listening mode with explicit opt-in transcription
- Deepfake video-call verification prompts
- Family dashboard and cross-channel scam timeline
- Production bundle-signing key and signed typology/model auto-updates (verification is implemented fail-closed; no key pinned yet)
- Bank and credit-union partner mode
- iOS share extension and store releases

## Limitations

US English only; text-only in v0.4.1 (no voice or caller-ID analysis); iOS share extension not yet included (paste instead); release signing, trademark/domain checks, and store submissions are pre-launch steps. Detection is benchmark-evaluated on synthetic data with no field validation yet — see the evaluation caveats above. Logistic regression over word and character n-grams can be evaded by paraphrase and novel typologies; it is one layer of the defense, not the whole product.

## Research background

WireBrake builds on the author's research in elder-fraud loss modeling, bank-assistant scam benchmarking (BankScamBench), and LLM governance and guardrails. The market and gap analysis behind the product is in [docs/market-comparison.md](docs/market-comparison.md); the end-to-end design is in [docs/build-plan.md](docs/build-plan.md).

## References

- Federal Bureau of Investigation, Internet Crime Complaint Center.
  *2025 Annual Report* (AI-related and elder-fraud losses).
  https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf
- Federal Trade Commission. *Protecting Older Consumers*,
  2025–2026. https://www.ftc.gov/system/files/ftc_gov/pdf/2026-older-adults-report-10192026.pdf
- Almeida, T. A., Gómez Hidalgo, J. M., & Yamakami, A. *SMS Spam
  Collection* [Dataset]. UCI Machine Learning Repository (dataset
  228). https://archive.ics.uci.edu/dataset/228/sms+spam+collection
- Khubaib, A. *Bank Scam Bench (Prototype)* (synthetic evaluation
  set used for v0.4.1). https://github.com/ahmedkhubaib47/bank-scam-bench
- Khubaib, A. *BankScamBench* (final benchmark, separate repository).
  https://github.com/ahmedkhubaib47/bankscambench

## Citation

If you use WireBrake, please cite it using the metadata in
[`CITATION.cff`](CITATION.cff):

> Khubaib, A. (2026). *WireBrake* (Version 0.4.1) [Software].
> https://github.com/ahmedkhubaib47/wirebrake

No DOI has been issued yet; `.zenodo.json` only prepares metadata
for a future deposit by the author.

## Author

**Ahmed Khubaib** — MS in Quantitative Risk Analysis and Management, Georgia State University (expected May 2027); BSc (Hons) Management Science, LUMS.
LinkedIn: [linkedin.com/in/ahmed-khubaib47](https://www.linkedin.com/in/ahmed-khubaib47)
