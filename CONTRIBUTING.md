# Contributing to Awesome Skydive Agents

Contributions are welcome and encouraged! Whether you're fixing a typo, adding a new project, or suggesting improvements, your help is appreciated. You can also talk to us in the [Realtime Agent community on Kordi](https://kordi.ai/g/kordi_gi_mdQJBEmHErtKzx7YUltcjjZUrPSCb5Oxjy1qFpAAotw).

## Scope

This list is for Skydive agents: open-source agents that, like OpenAI's Skydive, watch a live screen or camera, listen while the user is talking, and act in the same loop. It also covers the realtime models, building blocks, benchmarks and research those agents depend on.

- A project needs public code that runs, and either 5 GitHub stars or a demo of it working. Renamed copies of another project are not listed; forks with work of their own are.
- Turn-based computer-use agents and demos without public code are not listed.

## How to Contribute

1. **Fork the repository:** Click the "Fork" button in the top right corner of the GitHub page.

2. **Create a new branch:** Create a new branch for your changes. This keeps your changes separate from the main project until they're ready to be merged. A good branch name describes the changes you're making, e.g., `add-new-agent` or `fix-typo`.

   ```bash
   git checkout -b add-new-agent
   ```

3. **Make your changes:** Edit `README.md` and `README-zh.md` with your additions or corrections. If you cannot write one of the languages, say so in the pull request and a maintainer will add it. Please follow the existing format and style. When adding a new project, make sure to include:

    * The right section. A desktop agent goes by the systems it runs on today: Cross-Platform for two or more of macOS, Windows and Linux, otherwise Mac, Windows or Linux. Something that needs the official Skydive service goes in Skydive Clients and Integrations, and an add-on for a coding agent in Plugins and MCP Servers. If a new section is needed, give it an emoji and a one-line description under its heading, a card in `docs/readme_assets/index/` (copy one and change the emoji and text), and a line in the commented list under Projects, which [SkydiveIndex](https://realtimeagents.org/skydive-index/) reads its groups from.
    * In sections with a table, a row with the same columns as the rows around it, linked as `owner/repo`, with platforms written as icons (🍎 macOS, 🪟 Windows, 🐧 Linux, 📱 Android, 📲 iOS):

   ```markdown
   | [owner/repo](https://github.com/owner/repo)<br>![stars](https://img.shields.io/github/stars/owner/repo?style=flat-square&label=%E2%98%85) ![last commit](https://img.shields.io/github/last-commit/owner/repo?style=flat-square&label=updated) | — | Python | 🍎 🪟 | Gemini Live, Ollama |
   ```

    * If the project has a demo, a link to it in the Demo column: `<a href="https://link-to-the-demo">▶&nbsp;Demo</a>` in place of the `—`. We replace it with a picture when the project is added to [SkydiveIndex](https://realtimeagents.org/skydive-index/). Benchmarks and robotics projects have a description only, without a picture or demo link.
    * In the other sections, a list entry with a brief description:

   ```markdown
   - [Name](https://link) - What it is, in one or two sentences.
   ```

4. **Commit your changes:** Commit your changes with a clear and concise message explaining what you've done.

   ```bash
   git commit -m "Add owner/repo"
   ```

5. **Push your branch:** Push your branch to your forked repository.

   ```bash
   git push origin add-new-agent
   ```

6. **Create a pull request:** Go to the original repository and click the "New pull request" button. Select your forked repository and branch. Provide a clear title and description of your changes in the pull request.

7. **Review and merge:** Your pull request will be reviewed by the maintainers. They may suggest changes or ask for clarification. Once the review is complete, your changes will be merged into the main project.

## Guidelines

* **Keep it consistent:** Follow the existing format and style of `README.md`. This includes formatting, capitalization, and punctuation.
* **Star order:** Within each section, keep projects in order of GitHub stars.
* **Accurate information:** Ensure that all information is accurate and up-to-date. Double-check links and descriptions before submitting your changes.
* **One project per line:** List each project on a separate line for better readability.
* **Clear descriptions:** Write concise and objective descriptions. Report measurements as the project reports them, and leave out "best", "fastest" and "first" unless a measurement backs the claim.

Thank you for contributing!
