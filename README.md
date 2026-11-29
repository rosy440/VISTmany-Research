<div align="center">

# VISTmany Research
### Time-Based Financial Market Analysis & Quantitative Framework

[![Research Stage](https://img.shields.io/badge/Research_Stage-Stage_25-blue.svg)](https://vistmany.com/vistlab)
[![Platform](https://img.shields.io/badge/Platform-MetaTrader_5-orange.svg)](https://www.mql5.com/en/users/vistmany)
[![License](https://img.shields.io/badge/License-Copyright_VISTmany-red.svg)](#9-copyright-and-intellectual-property)

*[Time Language VISTmany (TLV)](https://vistmany.com/vistmany_terminology) | [Liquidity Activation Points (LAP)](https://vistmany.com/school)*

[Official Website](https://vistmany.com) • [VISTLAB](https://vistmany.com/vistlab) • [Telegram Community](https://t.me/vistmany) • [YouTube Overview](https://www.youtube.com/watch?v=LiO8z83gl-Y) • [MQL5 Blog](https://www.mql5.com/en/users/vistmany/blog)

</div>

---

## 🧭 Table of Contents
1. [About the Project](#1-about-the-project)
2. [Core Concept — Time Language VISTmany (TLV)](#2-core-concept--time-language-vistmany-tlv)
3. [Liquidity Activation Points (LAP)](#3-liquidity-activation-points-lap)
4. [iVISTscalp5 — Software Implementation](#4-ivistscalp5--software-implementation)
5. [Multi-Level Temporal Architecture](#5-multi-level-temporal-architecture)
6. [Research and Statistical Validation](#6-research-and-statistical-validation)
7. [Research Philosophy](#7-research-philosophy)
8. [Project Development](#8-project-development)
9. [Copyright and Intellectual Property](#9-copyright-and-intellectual-property)
10. [Disclaimer](#10-disclaimer)

---

## 1. About the Project

- **Overview:** Independent research and software development initiative focused on studying financial market behavior through time ([vistmany.com](https://vistmany.com)).
- **Core Exploration:** The role of temporal structures in market dynamics and the interaction between time, price, and liquidity to form market movements.
- **Central Research Question:** *When is the market ready to move?*
- **Methodological Shift:** Investigates time as a potential factor in market activation rather than treating price as the primary starting point.
- **Ecosystem Foundation:** Built around the [Time Language VISTmany (TLV)](https://vistmany.com/vistmany_terminology) methodology and its software implementation, the [`iVISTscalp5`](https://vistmany.com/products) indicator for MetaTrader 5.

---

## 2. Core Concept — Time Language VISTmany (TLV)

- **Fundamental Interaction:** Within the [Time Language VISTmany (TLV)](https://vistmany.com/vistmany_terminology) framework, the relationship between time and price is expressed as:
  $$\text{Market} = \text{Time} \times \text{Price}$$
- **Core Principle:** *The market moves when time activates price.*
- **Research Focus Areas:**
  - Temporal market structures.
  - [Liquidity Activation Points (LAP)](https://vistmany.com/school).
  - [Timing Spectrums](https://vistmany.com/school#lap-spectra) and Momentum Clusters.
  - Time–Price Alignment (TPA).
  - Price levels and structural interactions.
  - Market impulse formation.
  - Momentum exhaustion.
  - Liquidity behavior and market cycles.
- **Framework Status:** An evolving research framework whose hypotheses and interpretations are evaluated through historical data analysis and ongoing observation.

---

## 3. Liquidity Activation Points (LAP)

- **Definition:** A [Liquidity Activation Point (LAP)](https://vistmany.com/school) is a calculated temporal event associated with a potential activation of market movement.
- **Component Structure:**
  - **Time:** The calculated moment of potential activation.
  - **Direction:** The expected directional orientation.
  - **Expected Points:** The estimated scale of the potential price movement.
- **Operational Rule:** A timing is not an automatic trading entry or a guarantee of market movement; it represents a temporal observation point evaluated within the broader market structure.
- **Analysis:** Understanding how individual LAP events interact with neighboring timings and larger temporal structures.

---

## 4. iVISTscalp5 — Software Implementation

- **Identity:** [`iVISTscalp5`](https://vistmany.com/products) is a multi-level market timing and price structure indicator developed within the VISTmany project for MetaTrader 5 to support temporal market research.
- **Provided Outputs:**
  - Forecast timing events.
  - Expected movement direction.
  - Estimated movement range in points.
  - Multiple temporal scales.
  - Price channels and structural levels.
  - Volume-related levels.
  - Statistical deviations.
  - Timing Spectrums and Momentum Clusters.
  - Visualization of temporal and price interactions.
- **Instrument Versatility:** Works across metals, currencies, indices, stocks, commodities, and cryptocurrencies using default parameters.

---

## 5. Multi-Level Temporal Architecture

- **Architecture Principle:** The [Multi-Level Temporal Architecture](https://vistmany.com/school#lap-spectra) investigates the interaction between different temporal scales rather than treating every timing as an independent event.
- **Group A — Local Temporal Structures:**
  - 7–120 minutes.
  - Local activation.
  - Micro-synchronization.
  - Structural transitions.
  - Central temporal synchronization.
- **Group B — Macro Temporal Structures:**
  - 180–720 minutes.
  - Larger temporal formations.
  - Extended activation fields.
  - Directional persistence.
  - Macro-level interactions.
- **Objective:** Understand how larger temporal structures relate to local activation and how their alignment or divergence corresponds to different price trajectories.

---

## 6. Research and Statistical Validation

- **Methodology:** Developed through continuous historical data analysis, statistical research, and practical observation.
- **Focus Instrument:** Extensive research on XAUUSD (Gold) using M1 historical price data covering 2020–2026.
- **Key Research Parameters:**
  - Individual timing performance.
  - Horizontal timing spectrums and vertical temporal structures.
  - Group A and Group B interactions.
  - Expected movement versus actual price response.
  - MFE and MAE analysis.
  - TimeLife and activation phases.
  - Directional persistence and market exhaustion.
  - Weekday and expiration effects.
  - Divergence and alignment.
  - Historical stability and out-of-sample validation.
- **Development Stage:** Documented through Stage 25.
- **Distinction Principles:** Emphasizes separating repeated statistical observations, working research hypotheses, exploratory findings, and unconfirmed results (statistical relationships are not automatically interpreted as causal mechanisms or universal market laws).

---

## 7. Research Philosophy

- **Approach:** The VISTmany [Research Philosophy](https://vistmany.com/research) rejects the view of markets as isolated indicators or trading arrows, examining instead the complete sequence:
  $$\text{Time} \rightarrow \text{Activation} \rightarrow \text{Price Reaction} \rightarrow \text{Structural Interaction}$$
- **Primary Objectives:**
  - Determine when potential market activation occurs.
  - Analyze how price reacts to temporal events.
  - Evaluate how neighboring timings influence movement and local/macro structures interact.
  - Study how liquidity behavior affects impulse formation and under which conditions timing reactions strengthen or weaken.
- **Caveat:** A timing serves as a zone of attention and analysis, acknowledging that market behavior remains nonlinear and subject to volatility, liquidity, economic news, and external conditions.

---

## 8. Project Development

- **Integration:** Combines theoretical research, statistical analysis, and software development.
- **Evolution:** Continuously develops its methodology, expands historical research, and refines software tools.
- **Long-Term Goal:** Build a comprehensive framework for studying financial markets through temporal structures.

---

## 9. Copyright and Intellectual Property

> **© VISTmany Research. All Rights Reserved.**  
> **Developed by Vadym Zhukovskyi and Iryna Zhukovska.**

All original materials published in this repository—including VISTmany, Time Language VISTmany (TLV), iVISTscalp5, research methodology, terminology, concepts, analytical models, documentation, visual materials, and software components—are the intellectual property of their respective rights holders and are protected by applicable copyright and intellectual property laws.

- **Restrictions:** Without express written authorization, no part of this project may be reproduced, redistributed, copied, republished, presented as another person’s original work, modified, incorporated into derivative commercial products, used commercially, or used to reproduce/implement proprietary methodology, algorithms, or analytical models.
- **Default Status:** Public availability does not constitute a transfer of ownership, grant of permission, or default license. Third-party components remain subject to their respective licenses.

### 🌐 Official Project Links & Channels
- **Official Website:** [vistmany.com](https://vistmany.com)
- **Time Laboratory (VISTLAB):** [vistmany.com/vistlab](https://vistmany.com/vistlab)
- **Terminology (TLV):** [vistmany.com/vistmany_terminology](https://vistmany.com/vistmany_terminology)
- **Methodology & School (LAP):** [vistmany.com/school](https://vistmany.com/school)
- **Products (iVISTscalp5):** [vistmany.com/products](https://vistmany.com/products)
- **Research & Philosophy:** [vistmany.com/research](https://vistmany.com/research)
- **Telegram (Main):** [t.me/vistmany](https://t.me/vistmany)
- **Telegram (Gold Analysis):** [t.me/forecastvist](https://t.me/forecastvist)
- **YouTube Overview:** [Watch Video](https://www.youtube.com/watch?v=LiO8z83gl-Y)
- **MQL5 Blog:** [MQL5 Profile & Blog](https://www.mql5.com/en/users/vistmany/blog)
- **Substack:** [substack.com/@rosy440](https://substack.com/@rosy440)
- **Forex Factory Discussion:** [Thread 1390932](https://www.forexfactory.com/thread/1390932-a-dont-wake-up-late-a-time-based-trading?page=16)
- **Medium Publication:** [medium.com/@vistmany](https://medium.com/@vistmany)

---

## 10. Disclaimer

VISTmany is a research and software development project. The information, analytical models, statistical observations, and software tools presented in this repository are intended strictly for **research, educational, and analytical purposes**. 

They do not constitute investment advice, financial recommendations, or guarantees of future market performance. Historical statistical results do not guarantee similar outcomes in future market conditions.
