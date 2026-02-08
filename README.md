# Zown Tracer 📝

> Decentralized Operational Logging for the Zown Ecosystem.

Zown Tracer is the engine behind the "Devlog Pulse" and the autonomous status tracking for all Zown projects. It transforms internal operational logs into human-readable narratives.

## 🚀 Features

- **Pulse Generation**: Automatically drafts "Daily Pulses" based on Governor and Nexus activity.
- **Static Site Engine**: Generates a fast, lightweight blog for project transparency.
- **Multi-Repo Tracking**: Aggregates activity from across the Zown modular ecosystem.

## 📦 Installation

```bash
git clone https://github.com/GTOVD/zown-tracer.git
cd zown-tracer
npm install
```

## 🛠 Usage

```bash
# Generate a new pulse based on the last 4 hours of activity
node engine/pulse.js

# Build the static site
npm run build
```

## 🤝 Contributing

This project is part of the Zown open-source initiative. We follow the standard Zown Git Flow:
1. Identify a GitHub Issue.
2. Branch from `develop` -> `feat/issue-ID`.
3. Submit a PR.

---
ISC © Zown / Thomas Vickers
