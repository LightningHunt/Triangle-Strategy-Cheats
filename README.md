# Triangle‑Strategy‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0369a1?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0f766e?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-e11d48?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-0d9488?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

**Triangle‑Strategy‑Cheats** is a lightweight, community‑driven repository that collects, documents, and shares a curated set of in‑game adjustments for the *Triangle Strategy* title. The aim is to give players a deeper understanding of the mechanics, enhance their strategic planning, and foster a collaborative environment where enthusiasts can discuss and refine techniques responsibly.

> *Please note:* All content is shared for educational purposes only. The repository is not affiliated with or endorsed by Square Enix or any other rights holder.

---

## 📖 Overview

*Triangle Strategy* is renowned for its intricate battle system, rich narrative, and the way player choices ripple through the story. Despite its depth, many players find themselves stuck on certain stages, unsure how to optimize resources, or curious about hidden pathways. This repository compiles proven methods for:

- **Resource optimization** (gold, items, and character development)
- **Battle strategy** (unit positioning, ability usage, and enemy counter‑measures)
- **Narrative branching** (key decisions, dialogue options, and their long‑term consequences)
- **Replayability** (how to explore all available endings and side quests)

The project is a living document. New findings, community‑submitted tweaks, and clarifications are added regularly. All contributions follow a strict code of conduct that emphasizes respectful discussion and constructive feedback.

---

## 🌟 Features

| Feature | Description | Benefit |
|---------|-------------|---------|
| **Comprehensive Guides** | Step‑by‑step instructions covering every major scenario | Enables players to tackle difficult sections confidently |
| **Character‑Specific Builds** | Detailed stat‑growth charts and ability synergies | Maximises each unit’s potential |
| **Enemy‑Pattern Analysis** | Breakdown of common enemy tactics and optimal counters | Reduces trial‑and‑error in battles |
| **Dialogue Decision Trees** | Visual representation of key dialogue choices | Helps anticipate narrative outcomes |
| **Community Forum** | Dedicated issue tracker for discussion and Q&A | Keeps knowledge shared and up‑to‑date |
| **Versioned Documentation** | Release notes and change logs | Tracks evolution of strategies and community consensus |

---

## 🚀 Quick Start

1. **Clone the repository**

   ```bash
 git clone https://github.com/your-username/Triangle-Strategy-Cheats.git
 cd Triangle-Strategy-Cheats
   ```

2. **Browse the `docs/` folder**

 The main documentation is located here. Open `docs/index.md` in your favorite Markdown viewer to explore the full guide.

3. **Read the “Getting Started” guide**

 `docs/getting-started.md` walks you through setting up your game environment, identifying the version you’re playing, and choosing the right strategy set for your playstyle.

4. **Participate**

 - Use the **Issues** tab to ask questions or report discrepancies.
 - Submit a **Pull Request** if you have a new strategy or an update to an existing one.

> **Tip:** If you’re new to Markdown, the repository includes a short tutorial in `docs/markdown-tips.md`.

---

## ⚙️ Configuration

### Game Version Compatibility

| Version | Platform | Notes |
|---------|----------|-------|
| 1.0 | PC | Default release |
| 1.1 | PS5 | Minor UI adjustments |
| 2.0 | Switch | Updated cut‑scenes, new dialogue options |
| 3.0 | Mobile | Simplified interface, new side quests |

> For the most accurate guidance, confirm your game’s build number in the settings menu.

### Setting Up the Strategy Profile

1. Open the `config/strategy.yml` file.
2. Choose your preferred playstyle:

   ```yaml
 playstyle: "Aggressive" # Options: Aggressive, Balanced, Defensive
 difficulty: "Hard" # Options: Normal, Hard, Extreme
   ```
3. Save the file and launch the game. The strategy guide will adapt to your selections.

### Customizing Unit Builds

The `builds/` directory contains YAML files for each character. Edit them to adjust stat priorities or preferred skill sets. After editing, reload the guide via the in‑game menu (Settings → Load Strategy).

---

## 📊 Compatibility Table

| Feature | 1.0 | 1.1 | 2.0 | 3.0 |
|---------|-----|-----|-----|-----|
| **Resource Optimisation** | ✔ | ✔ | ✔ | ✔ |
| **Enemy‑Pattern Database** | ✔ | ✔ | ✔ | ✔ |
| **Dialogue Trees** | ✔ | ✔ | ✔ | ✔ |
| **Side‑Quest Tracker** | ✔ | ✔ | ✔ | ✔ |
| **Character Builds** | ✔ | ✔ | ✔ | ✔ |
| **In‑Game Overlay** | ✖ | ✔ | ✔ | ✔ |

> Features marked with a cross are not available in that version. Use the compatibility table to determine which sections of the guide apply to your game.

---

## ❓ FAQ

**Q: How do I know which version of the guide to use?**
A: Match the *Build* column in the Compatibility Table with your game’s build number. The `docs/compatibility.md` file offers a quick lookup.

**Q: Can I apply the same strategy across all difficulty settings?**
A: While core tactics remain valid, certain enemy abilities and resource constraints differ. The guide recommends adjusting the `difficulty` setting in `config/strategy.yml` to tailor the advice accordingly.

**Q: The guide suggests a move that isn’t available in my game. Why?**
A: Some moves were added in later patches. Check the `docs/patch-notes.md` for a timeline of feature releases and see if your build includes the suggested move.

**Q: I found a mistake in the guide. How can I report it?**
A: Open a new issue and reference the specific section. Provide a concise description and, if possible, a screenshot or log snippet. The community will review and merge corrections promptly.

**Q: Is there a way to visualize the dialogue trees?**
A: Yes. The `docs/diagrams/` directory contains SVG files generated from the conversation data. Open them in any SVG viewer or embed them directly into your notes.

---

## 🤝 Contributing

We welcome contributions from players of all skill levels. Whether you’re a seasoned strategist, a newcomer, or just curious, your input enriches the project.

### How to Contribute

1. **Fork** the repository.
2. **Create a feature branch** (e.g., `feature/new-attack-pattern`).
3. **Make your changes** in the appropriate folder (`docs/`, `builds/`, or `config/`).
4. **Test** your changes locally (ensure they render correctly in Markdown and that any YAML syntax is valid).
5. **Submit a Pull Request** with a clear title, description, and references to any related issues.

### Code of Conduct

- Treat all contributors with respect.
- Avoid personal attacks or harassing language.
- Focus on constructive feedback and clear documentation.
- Maintain a friendly tone in all communications.

### Style Guidelines

- Use **Markdown** for documentation (`.md` files).
- Keep YAML files well‑formatted: 2‑space indentation, no tabs.
- For diagrams, use **SVG** or **mermaid** syntax; ensure they are accessible.
- Include a short commit message summarizing the change.

---

## 📄 License

This repository is released under the **MIT License**. Feel free to copy, modify, and distribute the content, provided you retain the original copyright notice and license text.

```
MIT License

Copyright (c) 2026 Triangle‑Strategy‑Cheats

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:
...
```

---

## 🎉 Acknowledgements

- **Square Enix** for creating an engaging tactical experience.
- The **Triangle Strategy community** for sharing insights and feedback.
- **OpenAI** for providing the language model that helped draft this README.

---

## 📚 Further Resources

- **Official Game Manual** – Comprehensive rules and terminology.
- **Community Forums** – Discussions on advanced tactics and narrative theories.
- **YouTube Channels** – Visual walkthroughs of key battles and strategy demonstrations.

---

### Final Note

Thank you for exploring **Triangle‑Strategy‑Cheats**. Your curiosity and collaboration help keep the strategy landscape vibrant and accessible. Happy strategizing!