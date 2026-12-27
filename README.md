# Byko PM

**English** · [한국어](./docs/ko/README.md) · [日本語](./docs/ja/README.md) · [简体中文](./docs/zh-CN/README.md)

Plan a project in Obsidian and keep each issue in its own Markdown note. Use a board to see what is in progress, open an issue to read its history, or ask an AI assistant to find work that still needs a sprint.

**Korean interface · Free for personal and commercial work · Closed source**

![Issue list and Markdown details for a sample website launch](./images/issues.png)

[Issue board](./images/board.png) · [Project timeline](./images/timeline.png)

## Install

Requires Obsidian 1.12.7 or later. Tested on macOS with Obsidian 1.15.1. Mobile devices have not been tested.

- **Community plugins** — If Byko PM appears under **Settings → Community plugins → Browse**, select **Install**, then **Enable**.
- **Manual installation** — Back up your vault. Download `main.js`, `manifest.json` and `styles.css` from the same [GitHub release](https://github.com/bykolee0/byko-obsi-pm-release/releases). Put all three directly in `.obsidian/plugins/byko-obsi-pm/` inside your vault, restart Obsidian and enable Byko PM. The source code archives are not installable.

## Try it with a website launch

Once you have installed and enabled Byko PM in your vault, open the command palette and search for **Byko PM**. Choose **프로젝트 관리 열기** (Open project management).

1. **Create a project.** Choose **프로젝트 → 프로젝트 만들기** (Projects → Create project). Name it *Website launch*.
2. **Add two issues.** Open the project and choose **이슈 만들기** (Create issue). Add *Check mobile layout* and *Review pricing copy*.
3. **Schedule one issue.** Under **스프린트 → 스프린트 만들기** (Sprints → Create sprint), create a sprint. Open it and choose **이슈 추가** (Add issues) to add only *Check mobile layout*. Choose **선택 검토** (Review selection), then **확정** (Confirm).
4. **Find unscheduled work.** In **이슈** (Issues), select **필터 → 스프린트 → 미배정만** (Filter → Sprint → Unassigned only). Of those two issues, only *Review pricing copy* remains. Use **새 보기로 저장** (Save as new view) to reuse this filter when planning the next sprint.
5. **Check the record.** Open the issue and leave a comment using **댓글** (Comment). Then choose **원본 노트** (Open the original note). The comment is in the issue note alongside the description and activity history.

Switch between **목록** (List) and **보드** (Board) to review the same issues. The project list also offers **타임라인** (Timeline) for comparing project dates.

## What changes in your vault

Byko PM creates `PM/Workspace.md` when it initializes a new workspace. Each project, issue and sprint gets a separate Markdown note. An issue keeps its comments, progress and outcomes together.

Byko PM reads Markdown files across the vault to find work items and links. It stores the last view and diagnostics in the plugin's local data. It needs no Byko account and includes no telemetry or hosted backend. Opening external links or displaying remote embeds in Markdown can contact the corresponding sites. If **데이터 문제** (Data issues) asks you to confirm existing records, check your notes and backups before setting the baseline.

You can edit the title (`pm-title`) and priority (`pm-priority`) in the note. Use Byko PM to change status, dates, sprint assignments and relationships. Leave the plugin's metadata blocks intact so it can read the note again.

## Work with an AI assistant

AI is optional. On desktop, enable the [Obsidian CLI](https://obsidian.md/help/cli) and use an assistant that can run local terminal commands. Give it the vault name and a task. You can keep the PM tab closed.

> In my “Work” Obsidian vault, use Byko PM to list issues with no sprint, grouped by project. Show each issue's code and priority. Don't change anything.

An assistant with CLI access can also update issues. Review your assistant's permissions and data settings before sharing work material. Depending on its configuration, the assistant may send note content to its provider.

## License and support

Byko PM is closed source. Individuals and organizations can use it free of charge, including for commercial work and client projects. Modifying, externally redistributing or selling the plugin requires prior written permission. You retain your rights to your notes and work.

**License** · [English](./LICENSE) · [한국어](./docs/ko/LICENSE.md) · [日本語](./docs/ja/LICENSE.md) · [简体中文](./docs/zh-CN/LICENSE.md)

[Third-party notices](./THIRD_PARTY_NOTICES)

Report problems in [GitHub Issues](https://github.com/bykolee0/byko-obsi-pm-release/issues). Include your operating system, Obsidian and plugin versions, and steps to reproduce the problem. Issues are public, so use sample data and keep private vault files out of reports.
