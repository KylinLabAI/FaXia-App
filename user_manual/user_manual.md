﻿# FaXia — User Manual

[中文介绍](user_manual.zh.md)

![FaXia Logo](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/logo_256.png)

## Introduction

Welcome to FaXia. This manual guides you through every feature, organized by what you want to accomplish.

## Content Creator Guide

### Getting Started

#### Task: Install FaXia

**Prerequisites:**
- Windows 10+ (x64), macOS 11+, or Ubuntu 20.04+ / Fedora 36+ (x64)
- Node.js 20+ (for CLI users)

**Steps:**

1. Download the installer from [GitHub Releases](https://github.com/KylinLabAI/FaXia-App/releases/latest)
   - You will see: Download page with available installers for your platform

2. Run the installer and follow the prompts
   - You will see: Installation wizard guiding you through setup

3. Launch FaXia from your applications folder or start menu
   - You will see: The main application window with six tabs: Compose, Blogs, Comments, Settings, Account, and About (the Feedback button is in About)

**Expected result:** FaXia is installed and running successfully

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Installation blocked by system security | Go to System Preferences/Settings and allow the app from "Unknown Sources" |
| CLI command not found | Reinstall the desktop app (the CLI ships with it), or from a source checkout use `npm run start` and ensure Node.js is in your PATH |

#### Task: Configure Platform Credentials

**Prerequisites:**
- FaXia is installed and running
- You have accounts on the platforms you want to publish to

**Steps:**

1. Click on the Settings tab
   - You will see: Settings grouped into four sections: Platforms (platform credentials), Storage (App Data Directory, Blog Root Directory, Blog Repository), Advanced (Log Level), and AI (AI endpoint and Skills)

![Platform credentials](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/faxia-settings-3.png)

2. For each platform you want to configure:
   - Click on the platform name
   - Enter the required credentials (API tokens, app IDs, secrets, etc.) — cookie/Playwright platforms (Zhihu, Juejin, Toutiao, Weibo, WeChat) use **Login** instead: log in once and the session is persisted
   - Click Save

3. Click the **Test** button beside a configured platform to verify it
   - You will see: A status indicator showing success or failure for that platform

**Expected result:** All configured platforms show "Connected" status

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Credentials rejected | Double-check the API tokens and ensure they have sufficient permissions |
| Zhihu authentication fails | Switch Zhihu to Playwright mode in Settings — the desktop app bundles its own Chromium, so no Playwright install is needed (only source/CLI builds need `npx playwright install chromium`) |

### Daily Operations

#### Task: Publish an Article

**Prerequisites:**
- Platform credentials are configured and validated
- You have a Markdown article ready to publish

**Steps:**

1. Open the Blogs tab and switch to the Publish sub-tab
   - You will see: The Publish sub-tab with **Publish file…**, **Publish folder…**, and **Import folder…** actions

![Publish](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/faxia-publish.png)

2. Click "Publish file…" and choose your Markdown file
   - For a whole blog folder use "Publish folder…" instead, or "Import folder…" to copy an external blog folder into the library first

3. Tick the target platforms in the checklist (Pages, Toutiao, WeChat, Zhihu, Juejin, Weibo, and more)
   - You will see: Selected platforms ticked, with a "Published <date>" badge on platforms used before

4. (Optional) Enable "Dry run (no public post)" to preview without actual publishing
   - You will see: Preview of the publishing process

5. Click "Publish", then "Confirm publish"
   - You will see: Progress indicators for each platform showing success or failure

![Publishing progress](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/faxia-publishing.png)

**Expected result:** Article is published to selected platforms with direct links provided

![Publish results](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/faxia-published-blogs.png)

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Image upload fails | Check that images are referenced correctly in Markdown and that platform has image upload quota |
| One platform fails | Check platform-specific issues (API rate limits, content restrictions) |

#### Task: Update a Published Article

**Prerequisites:**
- Article was previously published using FaXia
- You have updated the Markdown file

**Steps:**

1. Edit your updated Markdown file

2. Open the Blogs tab and switch to the Publish sub-tab, then re-publish the same file ("Publish file…" or "Publish folder…")
   - You will see: The platform checklist with "Published <date>" badges from the previous run (the Published Posts sub-tab lists all previously published articles)

![Published history](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/faxia-settings-4.png)

3. FaXia updates the existing articles on platforms that support updates instead of creating duplicates
   - You will see: Progress indicators for each platform

**Expected result:** Existing articles are updated on all platforms that support in-place updates

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Update not found | Ensure the article was originally published through FaXia |

#### Task: Monitor Comments

**Prerequisites:**
- Platform credentials are configured
- Articles have been published and received comments

**Steps:**

1. Click on the Comments tab
   - You will see: Centralized view of comments from all connected platforms

![Comments](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/faxia-comments.png)

2. Filter comments by platform
   - You will see: Filtered list of comments

3. Each article shows its comment counts (total / unreplied) and a link that
   opens the platform's own comment page

**Expected result:** Comments are visible from one interface.

> Replying is supported: **Collect comments** sweeps every published article
> across all platforms in one step, then you can reply from the per-article
> thread (**Load comments** + per-comment **Reply** box) or the quick
> **Record reply** box. Replies are local-first — queued as `pending`, then
> `sent` or `failed` with the platform's reason, and a failed reply keeps its
> text for a retry. A platform without a comment thread falls back to
> **Manage on platform**.

**Troubleshooting:**

| Problem | Solution |
|---------|----------|
| Comments not loading | Check platform API credentials and rate limits |

### Settings

#### Task: Configure Data Directory

**Prerequisites:**
- FaXia is running

**Steps:**

1. Click on the Settings tab
2. Open the Storage section and click "App Data Directory"
3. Click "Browse" to select a folder for storing sessions, history, screenshots, and config
4. Click "Save"

![Data directory and log level](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/faxia-settings-1.png)

**Expected result:** Data directory is updated

#### Task: Configure Blog Settings

**Prerequisites:**
- FaXia is running

**Steps:**

1. Click on the Settings tab
2. Open the Storage section and find "Blog Root Directory"
3. Set the root folder where your blog Markdown files are stored (the git repository is derived from it, with local-only mode as an option)
4. Click "Save"

![Blog root directory](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/faxia-settings-2.png)

**Expected result:** Blog settings are updated

#### Task: Manage Account and Updates

**Prerequisites:**
- FaXia is running

**Steps:**

1. Click on the Account tab
   - You will see: Integration, app, device, and sign-in status

2. Sign in with a password, GitHub, or WeChat to activate your license

3. Open the About tab to click "Feedback" to send feedback, or "Check for updates" to look for a newer release (download progress and install are offered in-app when one is found)

![Account](https://gitee.com/KylinLab/FaXia-App/raw/master/user_manual/resources/faxia-account.png)

**Expected result:** Account and update status are shown

## Appendix

### Keyboard Shortcuts

FaXia does not register application-level keyboard shortcuts — every action is
performed with the mouse in the desktop UI. The table below is reserved for a
future release and is **not implemented**.

| Shortcut | Action (planned) |
|----------|------------------|
| Ctrl/Cmd + P | Open Publish tab |
| Ctrl/Cmd + L | Open Published tab |
| Ctrl/Cmd + C | Open Comments tab |
| Ctrl/Cmd + S | Open Settings tab |
| Ctrl/Cmd + Enter | Publish article |

### Glossary

| Term | Definition |
|------|------------|
| CLI | Command Line Interface - text-based interface for advanced users |
| Dry Run | Preview mode that simulates publishing without actual posting |
| Frontmatter | YAML metadata at the top of Markdown files for title, tags, etc. |
| Playwright | Browser automation tool used for platforms without official APIs |