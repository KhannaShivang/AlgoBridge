# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure
- `scripts/`: Contains the extension logic.
  - `background.js`: Main service worker (GitHub API integration, settings, sync logic).
  - `content.js`: Content script injected into LeetCode pages (submission monitoring, UI feedback).
  - `leetcode-parser.js`: Logic to scrape/fetch LeetCode data and parse editor code.
- `popup/`: UI files for the extension settings dashboard.
- `utils/`: Shared utilities (`languages.js` for mapping language names to extensions/comments, `html-to-markdown.js` for README generation, `llm-placeholder.js` for future LLM integration).
- `icons/`: Extension assets.
- `manifest.json`: Chrome Manifest V3 configuration.

## Development Tasks
- **Building/Running**: This is a Chrome Extension.
  - To test: Open `chrome://extensions/` in Chrome, enable "Developer mode", and click "Load unpacked", selecting the project root directory (`D:\AlgoBridge`).
  - No traditional build step is currently configured; it runs as raw JavaScript.
- **Testing**:
  - The core logic is split between `background.js` (GitHub API) and `content.js` (DOM interactions).
  - Use Chrome DevTools (Inspect views: background page, extension popup, and the content script in the LeetCode tab) to debug.
- **Adding Languages**: Update `LANGUAGE_MAP` in `utils/languages.js` to support more languages.
- **Git Commit**: Ensure all commit messages follow standard conventional commit formats (e.g., `feat:`, `fix:`, `docs:`).

## High-Level Architecture
1. **Trigger**: `content.js` observes DOM mutations on LeetCode submission results and intercepts `submit` clicks.
2. **Parsing**: When an "Accepted" submission is detected, `leetcode-parser.js` extracts the code, problem title, ID, difficulty, and stats.
3. **Sync**: Data is sent via `chrome.runtime.sendMessage` to `background.js`.
4. **GitHub Interaction**: `background.js` uses `GitHubService` to create/update files in the user's repository (`dsa-solutions` by default). It handles authentication, repo existence checks, and content updates (Base64 encoding).
5. **UI**: `popup/` provides a UI for users to input their GitHub PAT and configure settings (`chrome.storage.sync`).
