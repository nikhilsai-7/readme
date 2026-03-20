# 🛡️ ShieldRide: Parametric Income Protection for Q-Commerce

[![Hackathon](https://img.shields.io/badge/Guidewire-DEVTrails_2026-blue)](#)
[![Phase](https://img.shields.io/badge/Phase-1_Submission-success)](#)

**Team Name:** [Insert Team Name]  
**Video Pitch:** [Insert 2-Min Video Link Here]  

## 📌 TL;DR
ShieldRide is an AI-powered, zero-touch parametric insurance SDK designed specifically for India’s Q-Commerce delivery partners (Zepto, Blinkit, Swiggy Instamart). Moving beyond flawed linear indemnity, ShieldRide utilizes a "Step-Function" payout model to protect the rider's most critical asset: their **Milestone Progress**. 

Funded via a frictionless "Dynamic Wallet Sachet" and secured by hardware-level Sensor Fusion AI and multilingual algorithmic explainability, ShieldRide provides immediate financial protection against external micro-disruptions.

*Note: This platform strictly covers Loss of Income. It excludes health, vehicle, or accident coverage per hackathon constraints.*

---

## 1. The Operational Reality: The "Milestone Trap"
Q-Commerce relies on hyper-local "Dark Stores" with strict 1.5-2 km service radii. The economic reality for these riders is defined by the **Milestone Trap**. 

Base pay alone (₹25-₹35) barely covers vehicle depreciation and fuel. Approximately 35% to 40% of a rider's total weekly earnings is contingent upon hitting volume-based daily and weekly targets. If severe waterlogging forces a Dark Store to pause operations for 3 hours on a Friday evening, the rider suffers a "Weekly Cascade Effect". Missing just a few orders can cause them to miss a ₹1,200 weekly consistency bonus. 

ShieldRide exists to insure this specific, non-linear income elasticity.

---

## 2. Financial Architecture: Sachet Premiums & Step-Function Payouts
Traditional upfront premiums fail in the gig economy. ShieldRide aligns perfectly with the gig worker's payout cycle (the Wednesday "Hafte ka Hisaab").

### The Premium Collection (Dynamic Wallet Sachet)
We implement a micro-premium model. A tiny "Sachet" amount (e.g., ₹1.50) is deducted from every successful delivery into a proof-of-insurance escrow. Once the rider hits a weekly cap (e.g., ₹40), deductions stop. This is invisible to the rider and includes a "Switch-on/Switch-off" logic—if they don't ride, they don't pay.

### The Actuarial Payout (The Step-Function)
Payouts are not linear. We utilize an algorithmic formula: 
`P = f(T_disruption, D_week, H_peak)`

A 2-hour closure on a slow Wednesday morning might trigger a ₹150 payout, but the exact same closure on a peak Friday evening triggers a ₹500 payout to adequately compensate for the amplified loss of milestone potential.

---

## 3. Parametric Automation & Micro-Triggers
Our payouts are 100% automated via an objective API consensus layer, eliminating manual claim processing.

* 🌊 **Hydrological Disruption (Waterlogging):** Triggered when the Tomorrow.io API (or IMD AWS) registers sustained rainfall of `> 15mm/hr` over a 30-minute rolling window at the Dark Store's pincode.
* 🌫️ **Toxic Smog & GRAP Lockdowns:** Triggered when the CPCB (Central Pollution Control Board) real-time API registers an Air Quality Index (AQI) of "Severe Plus", triggering municipal bans on specific commercial two-wheelers in the operational zone.
* 🛑 **Civic Strikes (Bandhs) & Market Closures:** Triggered by a dual-consensus model: A mocked Civic Incident API registers a localized strike, corroborated by a sudden 100% drop in Dark Store order dispatch volume, compensating the rider for the forced idle shift.
* 📵 **Digital Blackouts:** Triggered when the Cloudflare Radar Outage Center (CROC) API registers an absolute loss of BGP routes or zero ASN traffic volume in the operational district.

---

## 4. AI-Powered Dynamic Weekly Pricing
Our pricing engine uses a **Generalized Linear Model (GLM)** powered by the **Tweedie distribution**. This is mathematically optimal for micro-duration insurance because it elegantly handles compound Poisson-Gamma distributions (where most weeks result in exactly zero claims, but when a disruption occurs, the loss follows a continuous positive distribution).

To balance hyper-local Dark Store data with broader city-wide risks, our AI applies **Credibility Theory** to calculate the weekly pure premium:

`Pc = Z * P_obs + (1 - Z) * P_expected`

*(Where `P_obs` is the localized risk, `P_expected` is the macro city risk, and `Z` is the statistical credibility factor).*

---

## 5. 🚨 Market Crash Pivot: Adversarial Defense & Anti-Spoofing
**Addressing the Phase 1 Threat Report: The 500-User GPS Syndicate**.

Basic OS-level checks (`isFromMockProvider`) are obsolete against syndicates using rooted devices (Magisk) and Smali patching. ShieldRide deploys a multi-layered adversarial defense architecture to crush fraud without penalizing honest workers.

1. **The Differentiation (Sensor Fusion Heuristics):** We shift from software coordinates to hardware physics. Our AI (Stacked-LSTM-AE) continuously cross-references the reported GPS trajectory with raw Inertial Measurement Unit (IMU) data (accelerometer/gyroscope). If a spoofed GPS claims a rider is navigating a flooded zone at 40 km/h, but the accelerometer registers a flat, zero-variance baseline, the physics mismatch triggers an un-bypassable fraud flag. We also monitor battery drain slopes (hardware GPS polling causes steep drain; background spoofing apps do not).
2. **The Data (Graph Neural Networks - GNN):** To dismantle the 500-user syndicate, our GNN maps the entire digital ecosystem. It evaluates "Relation-Level Attention". If 50 accounts simultaneously manifest in a flooded zone, sharing identical Smali-patched OS signatures and logging in via identical VPN subnets, the GNN identifies the centralized topology and programmatically severs the entire cluster from the payout pool.
3. **The UX Balance (Protecting Honest Workers):** Genuine storms cause natural network drops and GPS jitter. ShieldRide utilizes "Network Environment Scanning" as a fallback. If a user falls into a "grey zone" risk score, we silently scan localized Wi-Fi MAC addresses (BSSIDs) and cellular tower triangulation. If the local network environment corroborates the physical location, the honest claim is processed instantly without introducing user-facing friction.

---

## 6. Platform Workflow, Explainability & Tech Stack
Designed as a Mobile-First SDK embedded directly into the Q-Commerce app.

### The Zero-Touch Workflow & Agentic Explainability
1. **Active Monitoring:** The SDK silently pings the backend event bus with encrypted telemetry.
2. **Disruption & AI Check:** The API registers a threshold breach; the backend executes sub-second Sensor Fusion and GNN validation.
3. **Instant Action & LLM Explainability:** * *If Approved:* The parametric smart contract automatically credits the rider's wallet.
    * *If Denied (Algorithmic Transparency):* To build trust within the gig workforce, a lightweight Multilingual LLM Agent translates the raw API logs into a localized push notification explaining the deterministic reason. *(e.g., "Claim Denied: The rainfall in your operational zone was 12mm/hr. The payout threshold is 15mm/hr.")*

### Proposed Tech Stack (Phase 2 Roadmap)
* **Frontend (Mobile SDK):** React Native (Required for accessing native Android/iOS IMU telemetry for Sensor Fusion).
* **Backend & Event Bus:** Python (FastAPI) for high-frequency telematics polling.
* **AI/ML:** Scikit-learn (Tweedie GLM Pricing) & PyTorch (Sensor Fusion LSTM & GNN Syndicate Detection).
* **Explainability Agent:** Lightweight LLM (e.g., Llama-3 8B) for on-the-fly multilingual translation of API trigger logs.
* **APIs:** Tomorrow.io (Weather), MapmyIndia (Traffic), Cloudflare (Outages), Razorpay Sandbox (Payments).
