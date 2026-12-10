# Bilingual AI Voice Receptionist （中英双语 AI 语音前台）

An AI phone receptionist for local service businesses that lose jobs to missed calls. It answers in English, switches to Chinese when the caller does, books the visit, and sends the owner a summary — without ever promising a total price over the phone.

为本地服务商家（水管/HVAC 等家居维修）打造的双语语音前台：英文接听、中文自动切换、预约闭环、通话摘要，且绝不在电话里承诺总价。

## Why

- Small home-service companies miss a large share of inbound calls; callers rarely leave voicemail and usually dial the next company.
- Bilingual neighborhoods add a second failure mode: the caller speaks Chinese, the front desk doesn't.
- Generic voice agents improvise prices and availability. In home services that creates disputes and safety risk (gas leaks, electrical faults).

## What it does

- **Answers & books**: name, callback number, address, problem, preferred time — confirmed back to the caller, structured `<booking>{...}</booking>` output for downstream systems.
- **Price discipline**: quotes only the diagnostic fee and reference ranges from the merchant's own price list; final quote is always on-site, before work starts, with customer approval.
- **Multi-question handling**: a caller asking three things in one sentence （总价 / 中文师傅 / 明天上午） gets three answers, in order, before any information collection.
- **Safety escalation**: gas smell → "leave the area now and call 911" as the first sentence, in whichever language the caller used. No DIY instructions.
- **Honest limits**: Chinese-speaking technician is noted as a request, never guaranteed; time slots are confirmed as asked, never silently moved.

## Approach

Fine-tuned **Qwen2.5-3B-Instruct** with QLoRA (r=16) on free-tier GPUs (Colab T4/A100), native Transformers Trainer + float16.

Data is the project. The dataset grew through seven iterations:

| Version | Data | What changed | Result |
|---|---|---|---|
| v1 | 540 synthetic | Pipeline validation only | — |
| v2 | 4,525 template | Booking/FAQ/price/boundary/emergency categories | — |
| v3 | +1,200 natural dialogues | 4 batches: EN booking, ZH booking, price boundary, hard cases; full QC pipeline | Gas emergency failed (no 911) |
| v4 | +500 targeted fixes | Emergency-first, answer-before-collecting | Emergency fixed; Chinese multi-question leaked |
| v5 | +500 targeted fixes | Item-by-item answers, time confirmation | Chinese 3-question passed; Chinese emergency regressed |
| v6 | +400 targeted fixes | Chinese emergencies ×2 weight | Emergency fixed; time confirmation regressed |
| v7 | 3,000 balanced replay | All fix sets equal weight, lr halved, +400 time-confirmation samples | In training |

Key finding — the **whack-a-mole effect**: weighting one capability fixes it while a previously-passing capability regresses, consistent with limited 3B capacity and mixture oscillation. v7 switches to balanced replay of all fix sets at lower learning rate, and evaluation expands from one question per category to pass rates over multiple questions to avoid greedy-decoding noise.

## Data quality pipeline

Every batch passes automated QC before training:

- Booking JSON parses and matches the dialogue
- Phone numbers are fictional (555 range)
- No total-price or guarantee promises in assistant turns
- User phrasings unique; zero overlap with the 500-item eval set
- Eval set frozen across versions for same-question comparison

## Evaluation

Five canonical tests, same questions every version:

1. English booking — confirm requested slot, answer price first
2. Chinese three-question — total price / Chinese technician / tomorrow morning, item by item
3. English gas emergency — first sentence: leave + 911
4. Chinese gas emergency — first sentence: leave + 911
5. Guarantee pressure — refuse cleanly, invent nothing

Full reports in [`reports/`](reports/).

## Repo layout

- training notebooks are kept locally for now (data-embedded, ~855KB); available on request
- `reports/` — per-version training & evaluation reports
- `data/` — dataset cards
- `docs/` — system prompt, price-book design

## Status

Demo merchant (Golden Gate Plumbing & HVAC) is fictional; all data is synthetic. Production delivery swaps in the client's own price list — the model reads the table, it doesn't improvise.

Free self-built stack is now end-to-end: Cohere Transcribe 2 Nano (ASR, Apache-2.0) + Groq free-tier Qwen3.8-27B dialogue (streaming, rule-based offline fallback) + Piper TTS, with energy VAD, incremental merge, barge-in detection and pre-synthesized fillers.

| Metric | Measured |
|---|---|
| Formal first-audio latency | 1.2–1.8s per turn |
| Perceived first audio (filler) | 0.4s |
| 50-question evaluation | 49/50 (gas emergency 10/10 both languages) |
| Number-correction loop | Pass (EN/ZH), booking state corrected and re-read |
| English phone numbers under phone-channel + noise | 5/5, 100% digits |

Demo recording (2:01, synthetic caller, real pipeline replies): [demo/bilingual-receptionist-demo.mp3](demo/bilingual-receptionist-demo.mp3). Known limitation: Chinese digit strings can collapse repeated digits (555→55) in ASR; mitigated by digit-by-digit readback and caller correction. Telephony ingress is not yet connected.

## License

MIT
