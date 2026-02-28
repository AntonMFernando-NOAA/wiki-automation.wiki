## Progress Report, workflow for operational GEFS
### January 2026

**Major Accomplishments**
- **Automation / wiki tooling**: 2 PRs merged ([global-workflow#4497](https://github.com/NOAA-EMC/global-workflow/pull/4497), [global-workflow#4458](https://github.com/NOAA-EMC/global-workflow/pull/4458)); 4 commits in CommunityClassroom, global-workflow.
- **CI / testing infrastructure**: 1 PR merged ([global-workflow#4486](https://github.com/NOAA-EMC/global-workflow/pull/4486)); 3 commits in CommunityClassroom, global-workflow.
- **General workflow / feature development**: 2 PRs merged ([global-workflow#4392](https://github.com/NOAA-EMC/global-workflow/pull/4392), [global-workflow#4336](https://github.com/NOAA-EMC/global-workflow/pull/4336)); 5 commits in CommunityClassroom, global-workflow.

**Blockers / Issues**
- 1 PR in progress ([global-workflow#4492](https://github.com/NOAA-EMC/global-workflow/pull/4492)).

<details>
<summary>Details</summary>

### Merged Pull Requests
- [global-workflow#4497](https://github.com/NOAA-EMC/global-workflow/pull/4497): Hotfix PR: Fix Missing Cron Script Creation for Regular Crontab Title:
- [global-workflow#4486](https://github.com/NOAA-EMC/global-workflow/pull/4486): Link `upp.fd` Before Referencing Its Files in Workflow Setup
- [global-workflow#4458](https://github.com/NOAA-EMC/global-workflow/pull/4458): Add Email Notification System for scrontab-Launched Rocoto Workflows
- [global-workflow#4392](https://github.com/NOAA-EMC/global-workflow/pull/4392): Replace Links with `cpfs/cpreq` in Workflow Scripts
- [global-workflow#4336](https://github.com/NOAA-EMC/global-workflow/pull/4336): Refactor Tar Archiving Logic to Python-Based Implementation

### Open Pull Requests
- [global-workflow#4492](https://github.com/NOAA-EMC/global-workflow/pull/4492): Remove `path_exists` Calls from `stage_ic` YAMLs or Move them to `link_opt` Sections

</details>

---

# Monthly Progress Reports

Automatically generated end-of-month progress reports.

---

## Progress Report, workflow for operational GEFS
### February 2026

**Major Accomplishments**
- **EE2 compliance / environment variable rename**: 1 PR merged ([EMC_verif-global#216](https://github.com/NOAA-EMC/EMC_verif-global/pull/216)); commits in global-workflow and GDASApp replacing `HOMEgfs`/`HOMEverif_global` with `HOMEglobal` across scripts and test CMakeLists, advancing NCO production readiness.
- **Submodule / dependency updates**: Updated UFS_UTILS submodule reference in global-workflow for enhanced testing; opened [UFS_UTILS#1133](https://github.com/ufs-community/UFS_UTILS/pull/1133) to align the gfsv17 branch with the global-workflow gfsv17 branch.
- **Automation / wiki tooling**: Built and deployed a full GitHub activity tracking system — daily, weekly, and monthly automated wiki updates covering commits, PRs, reviews, and issues across all AntonMFernando-NOAA repositories; 10+ commits in wiki-automation.

**Blockers / Issues**
- 1 PR pending review/merge: [UFS_UTILS#1133](https://github.com/ufs-community/UFS_UTILS/pull/1133) — Update UFS_UTILS gfsv17 Branch to Ensure Compatibility with the g-w gfsv17 Branch.

<details>
<summary>Details</summary>

### Merged Pull Requests
- [EMC_verif-global#216](https://github.com/NOAA-EMC/EMC_verif-global/pull/216): Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global Naming

### Open Pull Requests
- [UFS_UTILS#1133](https://github.com/ufs-community/UFS_UTILS/pull/1133): Update UFS_UTILS gfsv17 Branch to Ensure Compatibility with the g-w gfsv17 Branch

### Commits
- [`a696b88`](https://github.com/NOAA-EMC/EMC_verif-global/commit/a696b88): Update HOMEverif_global path to use HOMEglobal
- [`b5ddfd4c`](https://github.com/AntonMFernando-NOAA/global-workflow/commit/b5ddfd4c): update ufs_utils for test
- [`b3fc0c79`](https://github.com/AntonMFernando-NOAA/GDASApp/commit/b3fc0c79): update HOMEgfs->HOMEglobal
- [`fe39f53`](https://github.com/AntonMFernando-NOAA/wiki-automation/commit/fe39f53e5a6153583f4b693caf6e42733d07b0d6): Improve weekly summary: add commit themes, reviews, comments, and narrative context
- [`d28afc3`](https://github.com/AntonMFernando-NOAA/wiki-automation/commit/d28afc3): Update scheduled execution time to 23:59 UTC
- [`fa84efb`](https://github.com/AntonMFernando-NOAA/wiki-automation/commit/fa84efb): Update wiki automation to run at 23:59 UTC (11:59 PM)
- [`3a25784`](https://github.com/AntonMFernando-NOAA/wiki-automation/commit/3a25784): Update automation schedule to 18:00 UTC (6pm)
- [`3b36f2c`](https://github.com/AntonMFernando-NOAA/wiki-automation/commit/3b36f2c): Add weekly automation and update daily to 10 UTC
- [`da29b99`](https://github.com/AntonMFernando-NOAA/wiki-automation/commit/da29b99): Fix repository name: use wiki-automation instead of wiki
- [`87b62fa`](https://github.com/AntonMFernando-NOAA/wiki-automation/commit/87b62fa): Add comprehensive setup script with wiki migration
- [`c0b8d5a`](https://github.com/AntonMFernando-NOAA/wiki-automation/commit/c0b8d5a): Initial commit: Automated wiki updates for all AntonMFernando-NOAA repos

</details>

---
