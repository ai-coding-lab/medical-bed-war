# 日本病院ベッド戦争 - 2025年問題シミュレーション

Japan Medical Bed Crisis Simulation — 2025 Problem Visualization

## Overview

Visualizes Japan's 2025 Problem: the hospital bed shortage caused by the rapid surge in elderly population.

- Japan map colored by prefecture-level bed occupancy (blue → red)
- Real-time simulation from 2000 to 2040
- Overflow particles represent "elderly with nowhere to go"
- HUD shows national stats: bed count, demand, shortage, and occupancy rate

## Usage

```bash
docker compose up -d
```

Open http://localhost:8888

## Data Sources

- 厚生労働省 病床数統計 (Ministry of Health, Labour and Welfare — Bed Count Statistics)
- 国立社会保障・人口問題研究所 日本の将来推計人口 (IPSS — Future Population Projections for Japan)
