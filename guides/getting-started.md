---
page-id: getting-started
title: Getting Started with Logic+ Online
audience: external
status: draft
version: 2.8.0
last-reviewed: 2026-11-23
---

## What is Logic+ Online?

Logic+ Online is a web-based tool for analysing construction schedules. You upload your project's schedule files, and Logic+ runs a set of analytics on them covering schedule health, delay risk and how the critical path behaves.

## Logging in

Go to **https://logicplus.smartcoro.com/login** and click **Sign In**.

New to Logic+? You can start a trial yourself: see [Signing Up](pages/signing-up.md). If your organisation has invited you, use the link in your invitation email. If you can't log in, contact **support@lware.com**.

## Choosing a workspace

Your projects live in a **workspace**. The workspace selector at the top of the screen, next to the Logic+ logo, shows which one you're in:

- **My Workspace**: your personal space. Only you can see projects here.
- **Your organisation's workspace**: shown under your organisation's name if you're on a Team or Enterprise licence. You see only the folders and projects your organisation has given you access to.

A project belongs to the workspace it was created in, and the two never mix: a project in My Workspace doesn't appear in your organisation's workspace, and the reverse is also true. **Check the selector before you create a project.** Logic+ reopens the last workspace you used in that browser, and switching workspace takes you back to All Projects.

> **Note:** In your organisation's workspace, your **role** on each folder and project (**View**, **Edit** or **Owner**) decides what you can see and do. If you've just joined and see *"Nothing has been shared with you yet"*, ask one of the **Project Admins** listed on that page to give you access. See [Permissions and Access](pages/permissions.md). For a project that's just for you, create it in **My Workspace**.

## Quick Start

1. **Create a project.** Check you're in the right **workspace** (see above), then add a project in [All projects](pages/all-projects) to hold your schedule files. You can put it in a folder.
2. **Upload a schedule.** Select the project, open [Schedule Manager](pages/schedule-manager) and drag in a schedule file (`.xer`, `.mpp`, `.pp` or `.xml`). Upload more than one to compare updates.
3. **Wait for processing.** The status shows **Processing…** while Logic+ reads the file, then **Ready**. If the **Data date** column shows **Not set**, add the date in **Edit schedule** before running analyses (see [Schedule Manager](pages/schedule-manager.md#schedules-without-a-data-date)).
4. **Explore the views.** Use the left-hand navigation to move between modules.

**Prefer to watch?** A short video covers the same steps:

<iframe width="100%" style="max-width:640px;aspect-ratio:16/9" src="https://www.youtube.com/embed/Q-hTNdksTDs" title="Logic+ Online Overview" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## The modules

The left-hand navigation has five modules:

- **[All Projects](pages/all-projects)**: create projects, organise them into folders and open the one you want to work in. It also shows who has access to each folder and project, and it's where you start each time you come back.
- **[Schedule Manager](pages/schedule-manager)**: upload schedule files for the selected project and track their processing. You also exclude schedules from analysis, archive and restore them, and add custom fields to tell uploads apart here.
- **[Schedule Viewer](pages/gantt-viewer)**: explore and compare schedules in the Gantt chart, including activity relationships, driving logic and how dates moved between updates.
- **[Analytics](pages/analytics-overview)**: nine automated checks covering schedule quality (DCMA, CIOB and other standards), forecasting (confidence, variance, completion date, float burn-down), and delay and risk (critical path evolution, bow wave compression, causes of change, and a Monte Carlo risk simulation).
- **[Delay Analysis](pages/delay-analysis)**: two methods. **Traceback** finds the activities driving project delay and attributes the delay day by day. **[Time-Impact Analysis](pages/time-impact-analysis)** models a hypothetical delay event and tests how it affects Practical Completion.

Most views only show useful data once you've selected a project with processed schedules.

## Getting help

Open **Documentation** from the user menu (top right, next to Sign Out) to reach this site from inside Logic+, then use the navigation on the left or the search box.

For anything this site doesn't answer, or to send feedback, contact **support@lware.com**.
