# Contributing

Thank you for helping keep this roadmap accurate. Information reflects **December 2026**, so the most valuable contributions are corrections and updates.

## Good contributions
- **Factual corrections:** a retired service, a renamed product, a changed default. Include a link to the official source.
- **Broken links** or commands that no longer work.
- **New topics** from [docs/ROADMAP-AND-GAPS.md](docs/ROADMAP-AND-GAPS.md), or other gaps you find.
- **Clearer explanations, better diagrams, extra self-check questions.**
- **Cross-cloud corrections** to the Azure, AWS and GCP alternatives tables.

## Rules for every document
1. Use the **18-section structure** (copy an existing document of similar size) and name the file `NN-Title-With-Dashes.md`, where `NN` is its place in the stage folder.
2. State the date the information reflects.
3. **Never quote prices, quotas or limits.** Write "check current pricing".
4. Define every acronym on first use. Write for a novice first.
5. Diagrams are **Mermaid** with labelled boxes and arrows. Avoid `;` and parentheses inside flowchart node labels, and preview the diagram on GitHub before you submit.
6. **No secrets or real credentials** in examples. Use placeholders such as `<tenant-id>`.
7. Mark links, commands and facts you could not verify with **verify**.
8. Put a new document in the stage folder where it belongs, after everything it needs. Renumber the later files in that folder, and update [LEARNING-PATH.md](LEARNING-PATH.md), the step numbers and the Previous and Next links.
9. Use relative links, URL-encode spaces as `%20`, and update the stage `README.md`, [TOPICS.md](TOPICS.md) and the root totals.
10. **Copyright:** write in your own words. Do not paste copyrighted text, screenshots or slides.

## Process
Open an issue for anything non-trivial, then submit a pull request. One topic per pull request. Describe what changed and give the source for any fact.
