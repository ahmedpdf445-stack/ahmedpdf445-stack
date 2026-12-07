<div align="center">

# Ahmed Emad

**Market risk and market microstructure in Python. I publish the results that fail.**

[![riskengine-var on PyPI](https://img.shields.io/pypi/v/riskengine-var?label=riskengine-var&color=0f766e)](https://pypi.org/project/riskengine-var/)
[![ghost-engine on PyPI](https://img.shields.io/pypi/v/ghost-engine?label=ghost-engine&color=0f766e)](https://pypi.org/project/ghost-engine/)
![python](https://img.shields.io/badge/python-3.9%2B-555555)
![license](https://img.shields.io/badge/license-MIT-555555)
[![last commit](https://img.shields.io/github/last-commit/ahmedpdf445-stack/riskengine?color=555555)](https://github.com/ahmedpdf445-stack/riskengine/commits/main)

</div>

I build risk engines and order-flow tooling, and I write down what the measurements say, including when the answer is no. Two libraries are on PyPI, each with a published validation report behind it. Every number below is produced by code in the linked repo, and the charts are generated from the repo's own results files, not drawn by hand.

---

## 01 · riskengine-var — do the VaR models hold up on real data?

[![riskengine coverage backtest](assets/7-coverage-backtest.png)](assets/7-coverage-backtest.png)

![riskengine coverage animation](assets/riskengine-coverage.gif)

**Question.** A 99% one-day VaR number is a claim about how often you should be wrong. Which of the standard estimators keep that promise on a real portfolio, and which only look right in-sample?

**Method.** Eight ETFs (SPY, QQQ, EFA, EEM, TLT, LQD, GLD, VNQ) at static weights, Yahoo Finance adjusted closes, 2006-12-04 to 2026-11-30. A 500-day rolling window, strictly out of sample: every forecast uses only prior data. Seven estimators are scored with Kupiec POF, Christoffersen independence and conditional coverage, the Basel traffic light, and the Acerbi-Szekely ES test. `examples/real_data_validation.py` writes [`docs/VALIDATION.md`](https://github.com/ahmedpdf445-stack/riskengine/blob/main/docs/VALIDATION.md); `examples/coverage_series.py` writes the forecast-by-forecast series the animation is drawn from.

**Result.** 4,530 forecasts per model. Six of the seven are rejected by the conditional coverage test at 5%. Plain historical gets the exception rate about right (1.10%) but the exceptions cluster in 2008 and 2020; normal-based models understate the tail (1.68% and 2.16% against a 1.00% target). Filtered historical simulation is the best of the daily models and is still rejected. EVT-GPD passes, but it was fitted every fifth day (906 tests, 8 exceptions), so the test has low power, and the repo says not to read it as a win. No model is declared best.

**Limits.** One asset-class mix, one weight vector, one window length. The observations overlap and are crisis-dominated, so the tests mainly show which models fail, not which one to ship. It is not a replacement for an institutional risk platform, and [`docs/LIMITATIONS.md`](https://github.com/ahmedpdf445-stack/riskengine/blob/main/docs/LIMITATIONS.md) says where it stops.

`pip install riskengine-var` · [PyPI](https://pypi.org/project/riskengine-var/) · [source](https://github.com/ahmedpdf445-stack/riskengine) · [validation](https://github.com/ahmedpdf445-stack/riskengine/blob/main/docs/VALIDATION.md) · 54 tests

---

## 02 · ghost-engine — is anyone copying a large order?

[![ghost detection sensitivity](assets/detection-sensitivity.png)](assets/detection-sensitivity.png)

![ghost sensitivity animation](assets/ghost-sensitivity.gif)

**Question.** A large order is worked as dozens of small child orders. If another participant is reconstructing that parent and trading in front of it, can you see it in public market data alone, and how much of the parent would they have to copy before you could?

**Method.** Reassemble child orders from the public tape (same-side prints within 2 ms), then parents (one side, no gap over 2 s, child size within 6× of the running median, at least 5 children). For each parent's children, look for same-side echoes 0-1000 ms later at a matching size and price, and build a lag spectrum in 1 ms bins. Significance comes from 200 shuffled anchor sets drawn from the same tape, side and pair, so searching a thousand bins cannot manufacture a hit. The sensitivity run injects a synthetic copier into the same recording at a known reproduction share and re-runs the detector.

```mermaid
flowchart LR
  T["Binance + Bybit public tape<br/>depth and trades, no key"] --> C["capture<br/>JSONL + manifest"]
  C --> CH["child orders<br/>same-side prints ≤2 ms apart"]
  CH --> P["parent orders<br/>≤2 s gaps · child size ≤6× · ≥5 children"]
  F["customer fills<br/>CSV / JSON"] --> P
  P --> L["follower test<br/>lag spectrum, 1 ms bins"]
  L --> N["null model<br/>200 shuffled anchor sets"]
  N --> V["verdict + confidence<br/>match rate · p-value · lag consistency"]
```

**Result.** 9.1 minutes of live Binance and Bybit spot tape: 63,529 prints, 18,184 child orders, 43 reconstructed parents, zero feed errors. Eight parents tested, and no cluster reproduced a parent's fills at a stable lag: match rates 0.00-0.20 against same-tape baselines of 0.00-0.06, p-values 0.93-1.00. The negative result has a stated reason: size cohesion, the fingerprint of one machine splitting an order, peaked at 0.263, so this window contained no equal-clip whale to copy. The test was not blind. A synthetic copier injected at an 8 ms lag was caught in both trials at 100% and 70% reproduction, in one of two at 50%, and missed at 30%, so at this parent size and tape density the detection floor is roughly half the parent.

**Limits.** Public tape carries no participant or order ids, so a copier is an anonymous cluster of executions, never a named firm. A negative verdict is not proof of absence. One 9.1-minute window is not a seven-day evidence run. Binance and Bybit tapes are analysed separately. The customer-fills path exists because identity requires the desk's own execution records.

`pip install ghost-engine` · [PyPI](https://pypi.org/project/ghost-engine/) · [source](https://github.com/ahmedpdf445-stack/ghost-engine) · [results](https://ahmedpdf445-stack.github.io/ghost/results.html) · 16 tests


# Ahmed Emad

**Market risk and market microstructure in Python. I publish the results that fail.**

[![riskengine-var on PyPI](https://img.shields.io/pypi/v/riskengine-var?label=riskengine-var&color=0f766e)](https://pypi.org/project/riskengine-var/)
[![ghost-engine on PyPI](https://img.shields.io/pypi/v/ghost-engine?label=ghost-engine&color=0f766e)](https://pypi.org/project/ghost-engine/)
![python](https://img.shields.io/badge/python-3.9%2B-555555)
![license](https://img.shields.io/badge/license-MIT-555555)
[![last commit](https://img.shields.io/github/last-commit/ahmedpdf445-stack/riskengine?color=555555)](https://github.com/ahmedpdf445-stack/riskengine/commits/main)

</div>

I build risk engines and order-flow tooling, and I write down what the measurements say, including when the answer is no. Two libraries are on PyPI, each with a published validation report behind it. Every number below is produced by code in the linked repo, and the charts are generated from the repo's own results files, not drawn by hand.

---

## 01 · riskengine-var — do the VaR models hold up on real data?

[![riskengine coverage backtest](assets/7-coverage-backtest.png)](assets/7-coverage-backtest.png)

![riskengine coverage animation](assets/riskengine-coverage.gif)

**Question.** A 99% one-day VaR number is a claim about how often you should be wrong. Which of the standard estimators keep that promise on a real portfolio, and which only look right in-sample?

**Method.** Eight ETFs (SPY, QQQ, EFA, EEM, TLT, LQD, GLD, VNQ) at static weights, Yahoo Finance adjusted closes, 2006-12-04 to 2026-11-30. A 500-day rolling window, strictly out of sample: every forecast uses only prior data. Seven estimators are scored with Kupiec POF, Christoffersen independence and conditional coverage, the Basel traffic light, and the Acerbi-Szekely ES test. `examples/real_data_validation.py` writes [`docs/VALIDATION.md`](https://github.com/ahmedpdf445-stack/riskengine/blob/main/docs/VALIDATION.md); `examples/coverage_series.py` writes the forecast-by-forecast series the animation is drawn from.

**Result.** 4,530 forecasts per model. Six of the seven are rejected by the conditional coverage test at 5%. Plain historical gets the exception rate about right (1.10%) but the exceptions cluster in 2008 and 2020; normal-based models understate the tail (1.68% and 2.16% against a 1.00% target). Filtered historical simulation is the best of the daily models and is still rejected. EVT-GPD passes, but it was fitted every fifth day (906 tests, 8 exceptions), so the test has low power, and the repo says not to read it as a win. No model is declared best.

**Limits.** One asset-class mix, one weight vector, one window length. The observations overlap and are crisis-dominated, so the tests mainly show which models fail, not which one to ship. It is not a replacement for an institutional risk platform, and [`docs/LIMITATIONS.md`](https://github.com/ahmedpdf445-stack/riskengine/blob/main/docs/LIMITATIONS.md) says where it stops.

`pip install riskengine-var` · [PyPI](https://pypi.org/project/riskengine-var/) · [source](https://github.com/ahmedpdf445-stack/riskengine) · [validation](https://github.com/ahmedpdf445-stack/riskengine/blob/main/docs/VALIDATION.md) · 54 tests

---

## 02 · ghost-engine — is anyone copying a large order?

[![ghost detection sensitivity](assets/detection-sensitivity.png)](assets/detection-sensitivity.png)

![ghost sensitivity animation](assets/ghost-sensitivity.gif)

**Question.** A large order is worked as dozens of small child orders. If another participant is reconstructing that parent and trading in front of it, can you see it in public market data alone, and how much of the parent would they have to copy before you could?

**Method.** Reassemble child orders from the public tape (same-side prints within 2 ms), then parents (one side, no gap over 2 s, child size within 6× of the running median, at least 5 children). For each parent's children, look for same-side echoes 0-1000 ms later at a matching size and price, and build a lag spectrum in 1 ms bins. Significance comes from 200 shuffled anchor sets drawn from the same tape, side and pair, so searching a thousand bins cannot manufacture a hit. The sensitivity run injects a synthetic copier into the same recording at a known reproduction share and re-runs the detector.

```mermaid
flowchart LR
  T["Binance + Bybit public tape<br/>depth and trades, no key"] --> C["capture<br/>JSONL + manifest"]
  C --> CH["child orders<br/>same-side prints ≤2 ms apart"]
  CH --> P["parent orders<br/>≤2 s gaps · child size ≤6× · ≥5 children"]
  F["customer fills<br/>CSV / JSON"] --> P
  P --> L["follower test<br/>lag spectrum, 1 ms bins"]
  L --> N["null model<br/>200 shuffled anchor sets"]
  N --> V["verdict + confidence<br/>match rate · p-value · lag consistency"]
```

**Result.** 9.1 minutes of live Binance and Bybit spot tape: 63,529 prints, 18,184 child orders, 43 reconstructed parents, zero feed errors. Eight parents tested, and no cluster reproduced a parent's fills at a stable lag: match rates 0.00-0.20 against same-tape baselines of 0.00-0.06, p-values 0.93-1.00. The negative result has a stated reason: size cohesion, the fingerprint of one machine splitting an order, peaked at 0.263, so this window contained no equal-clip whale to copy. The test was not blind. A synthetic copier injected at an 8 ms lag was caught in both trials at 100% and 70% reproduction, in one of two at 50%, and missed at 30%, so at this parent size and tape density the detection floor is roughly half the parent.

**Limits.** Public tape carries no participant or order ids, so a copier is an anonymous cluster of executions, never a named firm. A negative verdict is not proof of absence. One 9.1-minute window is not a seven-day evidence run. Binance and Bybit tapes are analysed separately. The customer-fills path exists because identity requires the desk's own execution records.

`pip install ghost-engine` · [PyPI](https://pypi.org/project/ghost-engine/) · [source](https://github.com/ahmedpdf445-stack/ghost-engine) · [results](https://ahmedpdf445-stack.github.io/ghost/results.html) · 16 tests

[![GHOST demo: a 3-minute synthetic run](assets/ghost-demo-poster.png)](assets/ghost-demo.mp4)

*Three-minute GHOST run on a synthetic dataset with a planted 8 ms copier. Synthetic throughout, not a market finding.*

---

## 03 · wfdecay — how much of a backtest survives out of sample?

A single backtest reports the best parameters found on the history it searched, which is biased upward by the search. `wfdecay` runs walk-forward validation, computes the probability of backtest overfitting (combinatorially symmetric cross-validation), the deflated Sharpe ratio, and the decay of out-of-sample Sharpe across folds.

Real data, 2006-12-04 to 2026-12-04, 1 bp cost per position change, long/flat:

| Asset, strategy | In-sample Sharpe | Out-of-sample | Buy and hold | PBO |
|---|---:|---:|---:|---:|
| SPY, SMA grid | 1.26 | 0.55 | 0.61 | 0.76 |
| SPY, momentum grid | 1.21 | 0.65 | 0.61 | 0.68 |
| EEM, SMA grid | 0.73 | 0.27 | 0.30 | 0.55 |
| GLD, SMA grid | 0.75 | 0.52 | 0.55 | 0.36 |

In-sample Sharpe is roughly double the out-of-sample Sharpe on equities, and that gap is what a single backtest hides. On a pure-noise control the selected candidate keeps 14% of its in-sample Sharpe. Only SPY momentum edges buy-and-hold, at 0.65 against 0.61, which is inside the noise. [source](https://github.com/ahmedpdf445-stack/wfdecay) · 8 tests

---

## 04 · other systems

**[SHIELD](https://github.com/ahmedpdf445-stack/shield-multi-agent)** — five agents in pure Python with no agent framework: a hand-written message bus, per-agent state machines, a watchdog, and MITRE ATT&CK mapping, correlating an open port and a brute-force burst into one incident. A from-scratch systems exercise, not an XDR. 12 tests.

**[KERNEL-SENTINEL](https://github.com/ahmedpdf445-stack/KERNEL-SENTINEL)** — process-behavior anomaly research on deterministic synthetic telemetry: a strict JSON Lines contract, a process-generation graph, a rolling baseline plus CUSUM, explainable alerts. It does not observe a real kernel, and the README says so on the first line.

---

## 05 · Sentinel Group

Sentinel Group is the name this work is published under: independent research and tooling for market risk and market microstructure, shipped as open-source libraries with their validation reports and negative results attached.

The method is the same in every project here. State the question, fix the method before looking at the answer, publish the sensitivity test alongside the result, and write the limits down before anyone asks. What exists today is on this page: two PyPI packages, the validation and results documents behind them, and the systems above. [Company page](https://www.linkedin.com/company/sentinel-holdings-group/)

---

## 06 · how I work

- Failing tests are reported as failures. `docs/VALIDATION.md` says REJECT six times and does not tune the window until it doesn't.
- Every project ships a limits section. riskengine says it is not Aladdin. SHIELD says it is not an XDR. KERNEL-SENTINEL says it does not see the kernel.
- A negative result gets the same treatment as a positive one: the method, the reason it came out negative, and the sensitivity test that says what the detector could have caught.

---

## contact

[ahmedpdf445-stack.github.io](https://ahmedpdf445-stack.github.io/) · [LinkedIn](https://www.linkedin.com/in/ahmed-emad-25b11140b) · [X](https://x.com/AhmedE51928) · [PyPI](https://pypi.org/user/ahmedpdf445/) · [ahmedpdf445@gmail.com](mailto:ahmedpdf445@gmail.com)

Charts are generated by [`scripts/make_charts.py`](scripts/make_charts.py) from `docs/VALIDATION.md`, `docs/coverage_series.csv` (riskengine) and `docs/RESULTS.md` (ghost-engine). No number in them is typed in by hand.
