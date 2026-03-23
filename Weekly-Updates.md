## Week of March 23–27, 2026
_Automatically maintained log of weekly activity across NOAA-EMC/global-workflow._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4664](https://github.com/NOAA-EMC/global-workflow/pull/4664) | global-workflow | Eliminate Reliance on CI Platform Settings in `generate_workflows.sh` and Prioritize Hosts Configuration | 🟢 Open |
| [#4658](https://github.com/NOAA-EMC/global-workflow/pull/4658) | global-workflow | Add GFS Low-Resolution Test Case | 🟢 Open |

### 💾 Work Summary
During the week of March 23–March 27, 2026, the developer focused on enhancing the global workflow by addressing configuration dependencies in the `generate_workflows.sh` script, as outlined in PR #4664. This effort aims to eliminate reliance on CI platform settings and prioritize hosts configuration for improved flexibility. Additionally, PR #4658 was opened to introduce a low-resolution test case for the GFS, contributing to the robustness of the testing framework. The developer also worked on rewriting summaries for pull request tables and LLM narratives, streamlining documentation and improving clarity.

---
## Week of March 16, 2026 (Week 12)
Active development week with **4 commits** across 3 repositories (global-workflow, GDASApp, global-workflow). **2 PRs merged**. **1 issue opened**. **1 issue closed**. Collaboration: 1 PR review, 3 issue comments.

### Work Summary

**Bug Fixes**
- global-workflow: HOTFIX: Remove Preamble Sourcing in `gempak` Scripts (#4662)
- global-workflow: HOTFIX: Remove Preamble Sourcing in `gempak` Scripts (#4662)

**Other Changes**
- global-workflow: Convert NET/global conversion scripts from Bash to Python (#4661)
- global-workflow: Convert NET/global conversion scripts from Bash to Python (#4661)

### Pull Requests

**Merged:**
- [global-workflow#4662](https://github.com/NOAA-EMC/global-workflow/pull/4662): HOTFIX: Remove Preamble Sourcing in `gempak` Scripts
- [global-workflow#4661](https://github.com/NOAA-EMC/global-workflow/pull/4661): Convert NET/global conversion scripts from Bash to Python

**Opened:**
- [global-workflow#4664](https://github.com/NOAA-EMC/global-workflow/pull/4664): Eliminate Reliance on CI Platform Settings in `generate_workflows.sh` and Prioritize Hosts Configuration

### Issues

**Opened:**
- [GDASApp#2092](https://github.com/NOAA-EMC/GDASApp/issues/2092): Remove Preamble Sourcing in GDAS Scripts

**Closed:**
- [GDASApp#2092](https://github.com/NOAA-EMC/GDASApp/issues/2092): Remove Preamble Sourcing in GDAS Scripts

### Collaboration Activity

**Code Reviews (1):**
- ✅ [GDASApp#2093](https://github.com/NOAA-EMC/GDASApp/pull/2093#pullrequestreview-3955320614): Remove preamble.sh sourcing from GDAS scripts

**Comments:** 3 (3 on issues, 0 on PRs)

<details>
<summary>Statistics</summary>

- **Repositories Active**: 3
- **Total Commits**: 4
- **PRs**: 2 merged, 2 opened
- **Issues**: 1 opened, 1 closed
- **Reviews**: 1
- **Comments**: 3

</details>

---

## Week of March 09, 2026 (Week 11)
Active development week with **6 commits** across 4 repositories (EMC_verif-global, global-workflow, EMC_verif-global, global-workflow). **3 PRs merged**. **5 PRs opened**. Collaboration: 2 PR reviews, 3 issue comments, 2 PR comments.

### Work Summary

**Bug Fixes**
- EMC_verif-global: update FIXglobal (#223)
- global-workflow: HOTFIX: Update `verif_global` Submodule to Fix GFS-to-Global Variable Conversion Bug (#4634)
- EMC_verif-global: update FIXglobal (#223)
- global-workflow: HOTFIX: Update `verif_global` Submodule to Fix GFS-to-Global Variable Conversion Bug (#4634)

**Other Changes**
- global-workflow: Standard Variables Separation and Dedicated Scripts for Bash_Utils and Preamble Functions (#4638)
- global-workflow: Standard Variables Separation and Dedicated Scripts for Bash_Utils and Preamble Functions (#4638)

### Pull Requests

**Merged:**
- [EMC_verif-global#223](https://github.com/NOAA-EMC/EMC_verif-global/pull/223): HOTFIX: Replace All GFS Variables with Global Variables
- [global-workflow#4638](https://github.com/NOAA-EMC/global-workflow/pull/4638): Standard Variables Separation and Dedicated Scripts for Bash_Utils and Preamble Functions
- [global-workflow#4634](https://github.com/NOAA-EMC/global-workflow/pull/4634): HOTFIX: Update `verif_global` Submodule to Fix GFS-to-Global Variable Conversion Bug

**Opened:**
- [global-workflow#4661](https://github.com/NOAA-EMC/global-workflow/pull/4661): Convert network/global conversion scripts from Bash to Python
- [global-workflow#4658](https://github.com/NOAA-EMC/global-workflow/pull/4658): Add GFS Low-Resolution Test Case

### Collaboration Activity

**Code Reviews (2):**
- 💬 [global-workflow#4661](https://github.com/NOAA-EMC/global-workflow/pull/4661#pullrequestreview-3946887086): Convert network/global conversion scripts from Bash to Python
- 💬 [global-workflow#4638](https://github.com/NOAA-EMC/global-workflow/pull/4638#pullrequestreview-3923735771): Standard Variables Separation and Dedicated Scripts for Bash_Utils and Preamble Functions

**Comments:** 5 (3 on issues, 2 on PRs)

<details>
<summary>Statistics</summary>

- **Repositories Active**: 4
- **Total Commits**: 6
- **PRs**: 3 merged, 5 opened
- **Issues**: 0 opened, 0 closed
- **Reviews**: 2
- **Comments**: 5

</details>

---

## Week of March 02, 2026 (Week 10)
Active development week with **6 commits** across 6 repositories (GDASApp, UFS_UTILS, global-workflow, GDASApp, global-workflow, UFS_UTILS). **4 PRs merged**. Collaboration: 2 PR reviews, 11 issue comments, 2 PR comments.

### Work Summary

**CI/Testing**
- global-workflow: Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) Naming (#4540)
- global-workflow: Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) Naming (#4540)

**Updates**
- GDASApp: Update EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) (#2073)
- UFS_UTILS: change gfs var -> global (#1132)
- GDASApp: Update EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) (#2073)
- UFS_UTILS: change gfs var -> global (#1132)

### Pull Requests

**Merged:**
- [GDASApp#2073](https://github.com/NOAA-EMC/GDASApp/pull/2073): Update EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal)
- [global-workflow#4591](https://github.com/NOAA-EMC/global-workflow/pull/4591): Update g-w gfsv17 Branch to the Latest UFS_UTILS Submodule Update in gfsv17 Branch
- [global-workflow#4540](https://github.com/NOAA-EMC/global-workflow/pull/4540): Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) Naming
- [UFS_UTILS#1132](https://github.com/ufs-community/UFS_UTILS/pull/1132): Update EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal)

### Collaboration Activity

**Code Reviews (2):**
- 💬 [global-workflow#4540](https://github.com/NOAA-EMC/global-workflow/pull/4540#pullrequestreview-3899255457): Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) Naming
- 💬 [global-workflow#4540](https://github.com/NOAA-EMC/global-workflow/pull/4540#pullrequestreview-3899951932): Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) Naming

**Comments:** 13 (11 on issues, 2 on PRs)

<details>
<summary>Statistics</summary>

- **Repositories Active**: 6
- **Total Commits**: 6
- **PRs**: 4 merged, 0 opened
- **Issues**: 0 opened, 0 closed
- **Reviews**: 2
- **Comments**: 13

</details>

---

## Week of February 23, 2026 (Week 9)
Active development week with **16 commits** across 9 repositories (EMC_verif-global, GSI-Monitor, wiki-automation, EMC_verif-global, GDASApp, GSI-Monitor, global-workflow, wxflow, UFS_UTILS). **3 PRs merged**. **6 PRs opened**. **1 issue closed**. Collaboration: 2 PR reviews, 6 issue comments, 2 PR comments.

### Work Summary

**Bug Fixes**
- wiki-automation: Fix daily summary: filter commits by author, use search API for PRs/issues
- wiki-automation: Fix repository name: use wiki-automation instead of wiki

**CI/Testing**
- GSI-Monitor: Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global Naming (#202)
- GSI-Monitor: Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global Naming (#202)

**New Features**
- wiki-automation: Add monthly progress report: script and workflow
- wiki-automation: Improve weekly summary: add commit themes, reviews, comments, and narrative context
- wiki-automation: Add weekly automation and update daily to 10 UTC
- wiki-automation: Add comprehensive setup script with wiki migration

**Other Changes**
- wiki-automation: Rewrite daily summary: narrative bullets per activity, context section

**Updates**
- EMC_verif-global: Update HOMEverif_global path to use HOMEglobal (#216)
- wiki-automation: Update scheduled execution time to 23:59 UTC
- wiki-automation: Update wiki automation to run at 23:59 UTC (11:59 PM)
- wiki-automation: Update automation schedule to 18:00 UTC (6pm)
- wiki-automation: Update wiki automation to use wiki-automation repo wiki
- _2 more..._

### Pull Requests

**Merged:**
- [EMC_verif-global#216](https://github.com/NOAA-EMC/EMC_verif-global/pull/216): Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global Naming
- [GSI-Monitor#202](https://github.com/NOAA-EMC/GSI-Monitor/pull/202): Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global Naming
- [UFS_UTILS#1133](https://github.com/ufs-community/UFS_UTILS/pull/1133): Update UFS_UTILS gfsv17 Branch to Ensure Compatibility with the g-w gfsv17 Branch

**Opened:**
- [GDASApp#2073](https://github.com/NOAA-EMC/GDASApp/pull/2073): Update EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal)
- [global-workflow#4591](https://github.com/NOAA-EMC/global-workflow/pull/4591): Update g-w gfsv17 Branch to the Latest UFS_UTILS Submodule Update in gfsv17 Branch
- [UFS_UTILS#1132](https://github.com/ufs-community/UFS_UTILS/pull/1132): Update EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal)

### Issues

**Closed:**
- [wxflow#67](https://github.com/NOAA-EMC/wxflow/issues/67): Add `link_skip` Method to `FileHandler` for Hybrid Linking Behavior

### Collaboration Activity

**Code Reviews (2):**
- 💬 [GDASApp#2073](https://github.com/NOAA-EMC/GDASApp/pull/2073#pullrequestreview-3843701724): Update EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal)
- 💬 [GSI-Monitor#202](https://github.com/NOAA-EMC/GSI-Monitor/pull/202#pullrequestreview-3862838296): Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global Naming

**Comments:** 8 (6 on issues, 2 on PRs)

<details>
<summary>Statistics</summary>

- **Repositories Active**: 9
- **Total Commits**: 16
- **PRs**: 3 merged, 6 opened
- **Issues**: 0 opened, 1 closed
- **Reviews**: 2
- **Comments**: 8

</details>

---

# Weekly Updates

Automatically maintained log of weekly activity across `NOAA-EMC/global-workflow`.

---

## Week of February 16–20, 2026

### 🔀 Pull Requests

| # | Repository | Title | Status |
|---|-----------|-------|--------|
| [#4540](https://github.com/NOAA-EMC/global-workflow/pull/4540) | global-workflow | Rename EE2 Environment Variables: Replace NET-Specific (`VARgfs`) with Global (`VARglobal`) names | 🟢 Open |
| [#4492](https://github.com/NOAA-EMC/global-workflow/pull/4492) | global-workflow | Remove `path_exists` Calls from `stage_ic` YAMLs or Move them to `link_opt` Sections | 🟢 Open |

### 💾 Work Summary

This week's work centered on the **EE2 environment variable renaming effort**, progressing systematically through the codebase to replace NET-specific `gfs`-prefixed variables (e.g. `HOMEgfs`, `VARgfs`) with their global equivalents (`HOMEglobal`, `VARglobal`). Changes spanned scripts, YAML configs, submodules (gdas, ufs_utils), and conversion utilities across branches `maint/EE2_rename` and `maint/gfs17_EE2_global`. In parallel, the `maint/path` branch continued tracking upstream `develop`, and a new `feature/daily-wiki-automation` branch was set up to automate weekday wiki activity summaries via GitHub Actions.

---
