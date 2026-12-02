# Plastic Policy Simulator

A teaching and screening tool that shows what different plastic laws change: plastic reaching the ocean, climate emissions, the cost to households, jobs, recycling rates by material, microplastics, and household sorting time. It covers California, Oregon, Colorado and Wisconsin, plus programs abroad and a comparison with South Korea.

**Live site:** https://georgewhuber.github.io/plastic-policy-simulator/

The whole site is one self-contained file, `index.html`, so it runs in any browser without a server or an account.

## Author and disclosure
Made by George W. Huber, Richard Antoine Professor of Chemical Engineering at the University of Wisconsin–Madison, for CBE 562 (Plastic Recycling). No federal or private funding was provided to make this website.

This is a screening-level teaching model with stated assumptions, not a regulatory analysis. Every assumption and source is listed on the Simulator tab under "For experts".

## Feedback and data
Use the **Send feedback** button on the site. It opens an email to the author with a structured message. Every message has a subject line that starts with `[PPS-FEEDBACK]`, followed by a type tag:

| Tag | Meaning |
|---|---|
| `[PPS-FEEDBACK][DATA]` | New data or a correction (with value, units and source) |
| `[PPS-FEEDBACK][ERROR]` | Something looks wrong or broken |
| `[PPS-FEEDBACK][IDEA]` | A policy or feature to add |
| `[PPS-FEEDBACK][COMMENT]` | General comment |

Each message also includes the site version, the state, the page section, and a scenario code. To see the scenario the sender was looking at, paste that code into "Paste a scenario code" on the Simulator tab.

## Versions
- The version number is shown at the bottom of the page and in `CHANGELOG.md`. The format is year.month.day.
- Every change to `index.html` is a commit, so you can open, compare or restore any earlier version under **History**.
- Major versions are also saved as GitHub **Releases**.

### To publish an update
1. Open the repository on GitHub and click **Add file → Upload files**.
2. Drag in the new `index.html`. It replaces the old one.
3. Write a short commit message, for example `v2026.12.10: add straw data from reviewer`.
4. Click **Commit changes**. The site updates within about a minute.
5. Add a line to `CHANGELOG.md`.

### To roll back
1. Open `index.html` → **History**.
2. Open the version you want and download it with **Raw**.
3. Upload it again as above.

## License
Copyright (c) 2026 George W. Huber. All rights reserved.

You may view and use the website, and cite or link to it. You may not copy, modify, redistribute or reuse the code or content without written permission. See [LICENSE](LICENSE), and ask for permission at gwhuber@wisc.edu.
