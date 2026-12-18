<p align="center">
  <img src="banner.svg" alt="Atif Aslam: Founder of Keyreckon, creator of FDASH Terminal, independent trader and market researcher" width="100%">
</p>

<p align="center">
  <a href="https://atifrai.github.io/atif-aslam-website/"><img src="https://img.shields.io/badge/Website-atifrai.github.io-1f3dff?style=for-the-badge&labelColor=07080d" alt="Website"></a>
  <img src="https://img.shields.io/badge/Focus-Quantum--risk_%C2%B7_Markets-ff7a1a?style=for-the-badge&labelColor=07080d" alt="Focus: quantum risk and markets">
  <img src="https://img.shields.io/badge/UK_financial_services-12_years-b9c8ff?style=for-the-badge&labelColor=07080d" alt="12 years in UK financial services">
</p>

---

### `> whoami`

I build tools at the meeting point of **blockchain security** and **financial markets**.

- **Keyreckon** shows organisations holding Bitcoin which of their addresses a future quantum computer could attack, and what to move first.
- **FDASH Terminal** tests whether a trading strategy has a real edge or was simply lucky.

Behind both are 12 years in regulated UK financial services, at Royal Bank of Scotland and Co-op, working with AML, KYC and fraud controls every day.

---

### `> ls ./projects`

<table>
<tr>
<td width="50%" valign="top">

#### 🔐 Keyreckon
**Quantum-exposure screening for Bitcoin**

- Rates each address: *Exposed now*, *Exposed while spent*, *Check needed* or *No funds*
- Validates Base58Check, bech32 and bech32m before rating
- Estimates the network fee to move funds to a new address
- Runs in the browser and never asks for private keys
- 14 built-in self-tests against published Bitcoin and Ethereum standards
- Board-ready PDF report with the reason for every rating
- Ethereum and Solana in preview

[**Try the address checker →**](https://atifrai.github.io/atif-aslam-website/#keyreckon)

</td>
<td width="50%" valign="top">

#### 📈 FDASH Terminal
**Market research and strategy validation**

- Equities, ETFs, commodities and crypto
- Strategy Lab with execution, cost and risk settings
- Validation: random-timing luck test, Deflated Sharpe, parameter sweep, walk-forward
- Portfolio planner and risk-parity lab
- Screener, risk, forecast and AI analyst views
- Built in Python and React

[**Try the strategy lab →**](https://atifrai.github.io/atif-aslam-website/#fdash)

</td>
</tr>
</table>

<sub>Keyreckon is a screening tool. It does not make coins quantum-resistant. FDASH Terminal is for research and education, not investment advice.</sub>

---

### `> cat ./method.md`

| Layer | What I look at |
|---|---|
| 🌍 **Economic cycle** | Interest rates, inflation, central bank liquidity, the US dollar |
| 📊 **Fundamentals** | Financial statements, earnings, balance-sheet strength, valuation, sector analysis |
| 🕯️ **Technical timing** | Price structure, candlestick patterns, moving averages, support and resistance |
| 🛡️ **Risk** | Volatility, beta, Sharpe ratio, Jensen's alpha, diversification, benchmarking |

Trading my own capital since 2021. Every idea is sized by its risk as well as its return.

---

### `> stack --list`

**Build**<br>
<img src="https://img.shields.io/badge/Python-07080d?style=flat-square&logo=python&logoColor=b9c8ff" alt="Python"> <img src="https://img.shields.io/badge/React-07080d?style=flat-square&logo=react&logoColor=b9c8ff" alt="React"> <img src="https://img.shields.io/badge/JavaScript-07080d?style=flat-square&logo=javascript&logoColor=b9c8ff" alt="JavaScript"> <img src="https://img.shields.io/badge/HTML%2FCSS-07080d?style=flat-square&logo=html5&logoColor=b9c8ff" alt="HTML/CSS">

**Blockchain**<br>
<img src="https://img.shields.io/badge/Bitcoin-07080d?style=flat-square&logo=bitcoin&logoColor=ff7a1a" alt="Bitcoin"> <img src="https://img.shields.io/badge/Ethereum-07080d?style=flat-square&logo=ethereum&logoColor=ff7a1a" alt="Ethereum"> <img src="https://img.shields.io/badge/Solana-07080d?style=flat-square&logo=solana&logoColor=ff7a1a" alt="Solana"> <img src="https://img.shields.io/badge/SHA--256-07080d?style=flat-square&logo=letsencrypt&logoColor=ff7a1a" alt="SHA-256"> <img src="https://img.shields.io/badge/Post--quantum_risk-07080d?style=flat-square&logo=quantconnect&logoColor=ff7a1a" alt="Post-quantum risk">

**Markets and compliance**<br>
<img src="https://img.shields.io/badge/Backtesting-07080d?style=flat-square&logo=plotly&logoColor=b9c8ff" alt="Backtesting"> <img src="https://img.shields.io/badge/Portfolio_construction-07080d?style=flat-square&logo=databricks&logoColor=b9c8ff" alt="Portfolio construction"> <img src="https://img.shields.io/badge/AML_%C2%B7_KYC-07080d?style=flat-square&logo=securityscorecard&logoColor=b9c8ff" alt="AML · KYC"> <img src="https://img.shields.io/badge/Fraud_prevention-07080d?style=flat-square&logo=springsecurity&logoColor=b9c8ff" alt="Fraud prevention">

---

### `> git log --career`

My career, written as a blockchain. Each block carries the hash of the one before it.

```text
block  year  role          prev       hash
  0    2012  RBS           00000000   6dbcde85
  1    2014  Co-op         6dbcde85   11007572
  2    2021  Independent   11007572   9fec4f27
  3    2025  Keyreckon     9fec4f27   e54f2ed7   ← head
```

<details>
<summary>Verify it yourself</summary>

```python
import hashlib

prev = "0" * 64
for year, role in [("2012", "RBS"), ("2014", "Co-op"), ("2021", "Independent"), ("2025", "Keyreckon")]:
    prev = hashlib.sha256(f"{prev}|{year}|{role}".encode()).hexdigest()
    print(year, role, prev[:8])
```

Change one block and every hash after it stops matching. That is why blockchain records are hard to alter.

</details>

---

<p align="center">
  <a href="https://atifrai.github.io/atif-aslam-website/"><b>atifrai.github.io/atif-aslam-website</b></a>
</p>
