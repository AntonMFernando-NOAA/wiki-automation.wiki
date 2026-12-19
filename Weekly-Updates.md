## Week of 12/14/2026-12/18/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5498](https://github.com/NOAA-EMC/global-workflow/pull/5498) | global-workflow | [port/gfs.v17_nimbus] Fix Rocoto dependencies for atmospheric and gridded-wave product tasks | 🟣 Merged |
| [#5496](https://github.com/NOAA-EMC/global-workflow/pull/5496) | global-workflow | [port/gfs.v17_nimbus] Add Nimbus util_shared and AWIPS g2 workaround | 🟣 Merged |
| [#189](https://github.com/NOAA-EMC/gfs-utils/pull/189) | gfs-utils | [feature/v17_nimbus] Nimbus build | 🟣 Merged |
| [#1688](https://github.com/NOAA-EMC/UPP/pull/1688) | UPP | Update MODULEPATH for nco-core and crtm modules | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| ufsatm (nimbus_update_path branch) | Update UPP submodule URL and branch for nimbus update path |
| UPP (nimbus_update_path branch) | Update MODULEPATH for nco-core and crtm modules |
| ufs-weather-model (nimbus_update_path branch) | Update Nimbus module path in regression testing script · Update MODULEPATH for Nimbus/Intel Classic environment · Update subproject commit reference for UFSATM |
| GSI-ENKF (update_nimbus_path branch) | Update module file paths in gsi_nimbus.oneapi.lua for Nimbus compatibili… · Update module file paths in gsi_nimbus.oneapi.lua for compatibility with… · Update NCIO environment variables and adjust GSI binary source directory… |
| GSI-utils (nimbus_path_update branch) | Fix MODULEPATH path in gsiutils_nimbus.oneapi.lua · Fix ncio_ROOT path handling for Nimbus installation |
| gfs-utils (nimbus_path_update branch) | [feature/v17_nimbus] Nimbus build (#189) · Fix module path for Nimbus Spack stack in gfsutils_nimbus.intel.lua |
| gfs-utils (nimbus_path_update0 branch) | Fix module path for stack_core in gfsutils_nimbus.intel.lua · Add additional module loads for dependencies in gfsutils_nimbus.intel.lu… |
| global-workflow (bugfix/rocoto-product-sentinels branch) | Fix Rocoto product sentinel dependencies |
| global-workflow (nimbus_ecflow_highres branch) | [port/gfs.v17_nimbus] Add Nimbus util_shared and AWIPS g2 workaround (#5… · [port/gfs.v17_nimbus] Fix Rocoto dependencies for atmospheric and gridde… · Add hpss_to_gcs.sh script for transferring data from HPSS to GCS and upd… |
| global-workflow (nimbus_update_waveawips branch) | Update NIMBUS environment for waveawipsgridded step and add util_shared … · Refactor util_shared module loading in gw_run.nimbus.lua · Update util_shared setup in waveawipsbulls.sh and remove legacy module l… |
| global-workflow (update_nimbus_paths branch) | [port/gfs.v17_nimbus] Add Nimbus util_shared and AWIPS g2 workaround (#5… · [port/gfs.v17_nimbus] Fix Rocoto dependencies for atmospheric and gridde… · Add hpss_to_gcs.sh script for transferring data from HPSS to GCS and upd… |
| GDASApp (update_nimbus_path branch) | Update Nimbus module paths to reflect new directory structure · Update nimbus.intel.lua to include additional library loads and environm… · Update nimbus.intel.lua to change file paths for CRTM_FIX, GDASAPP_TESTD… |
| GSI-Monitor (nimbus_update_path branch) | update MODULEPATH in nimbus modulefiles to correct file path |
| UFS_UTILS (nimbus_update_path branch) | Update MODULEPATH for NIMBUS environment configurations · Add additional module loads for NIMBUS environment |


### 💾 Work Summary
Merged several important updates in the global-workflow repository, including fixes for Rocoto dependencies related to atmospheric and gridded-wave product tasks in PR [#5498](https://github.com/NOAA-EMC/global-workflow/pull/5498) and added Nimbus runtime support for the util_shared port in PR [#5496](https://github.com/NOAA-EMC/global-workflow/pull/5496). Continued work on the UPP repository by updating the MODULEPATH for NCO core and CRTM modules, which is currently open in PR [#1688](https://github.com/NOAA-EMC/UPP/pull/1688). In parallel, multiple branches focused on refining the Nimbus module paths and compatibility across various components, including updates for GSI and gfs-utils to ensure seamless integration with the Nimbus environment. Additionally, reviewed PR [#5496](https://github.com/NOAA-EMC/global-workflow/pull/5496) to provide feedback on the recent changes.

---

## Week of 12/7/2026-12/11/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5486](https://github.com/NOAA-EMC/global-workflow/pull/5486) | global-workflow | [port/gfs.v17_nimbus] Add Nimbus support for GFS cycled testing | 🟣 Merged |
| [#5475](https://github.com/NOAA-EMC/global-workflow/pull/5475) | global-workflow | [port/gfs.v17_nimbus] Update Scripts to RUN C96C48mx500_S2SW_cyc_gfs | 🟣 Merged |
| [#189](https://github.com/NOAA-EMC/gfs-utils/pull/189) | gfs-utils | [feature/v17_nimbus] Nimbus build | 🟢 Open |
| [#5487](https://github.com/NOAA-EMC/global-workflow/pull/5487) | global-workflow | [port/gfs.v17_nimbus] Remove rdbfmsua from the workflow | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| gfs-utils (nimbus_build branch) | Reapply "Remove obsolete files related to the rdbfmsua project, includin… · Reapply "Remove rdbfmsua build logic and related checks from CMake and b… |
| global-workflow (gfs_utils_update branch) | [port/gfs.v17_nimbus] Update Scripts to RUN C96C48mx500_S2SW_cyc_gfs (#5… · [port/gfs.v17_nimbus] Add Nimbus support for GFS cycled testing (#5486) · Remove rdbfmsua.x and rdbfmsua.fd from the workflow execution list |
| global-workflow (nimbus_half_cyc branch) | [port/gfs.v17_nimbus] Update Scripts to RUN C96C48mx500_S2SW_cyc_gfs (#5… · Update memory allocation for NIMBUS machine in config.resources · Set CRTM_FIX environment variable for GFS run on Nimbus |
| global-workflow (nimbus_update_waveawips branch) | [port/gfs.v17_nimbus] Update Scripts to RUN C96C48mx500_S2SW_cyc_gfs (#5… · [port/gfs.v17_nimbus] Add Nimbus support for GFS cycled testing (#5486) · Add support for TOCGRIB2_STRIP_EXTRACT in waveawipsgridded step and upda… |

### 💾 Work Summary
Merged updates to enhance Nimbus support for GFS cycled testing in the [global-workflow](https://github.com/NOAA-EMC/global-workflow/pull/5486), which included necessary configurations for host and environment settings. Continued refining scripts to facilitate the execution of the C96C48mx500_S2SW_cyc_gfs case on Nimbus, as outlined in PR [#5475](https://github.com/NOAA-EMC/global-workflow/pull/5475). In parallel, work progressed on the gfs-utils/nimbus_build branch to remove obsolete files and build logic associated with the rdbfmsua project, streamlining the codebase. Additionally, an issue was opened regarding a segmentation fault in NCEPLIBS-g2 related to the tocgrib2 functionality, documented in [#856](https://github.com/NOAA-EMC/NCEPLIBS-g2/issues/856). PRs were reviewed, including comments on [#5486](https://github.com/NOAA-EMC/global-workflow/pull/5486).

---

## Week of 11/30/2026-12/4/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5465](https://github.com/NOAA-EMC/global-workflow/pull/5465) | global-workflow | [port/gfs.v17_nimbus] fix ENSMEM checks and update run versions, FSYNC and docs | 🟣 Merged |
| [#5444](https://github.com/NOAA-EMC/global-workflow/pull/5444) | global-workflow | [port/gfs.v17_nimbus] Enable running jobs on NIMBUS | 🟣 Merged |
| [#184](https://github.com/NOAA-EMC/gfs-utils/pull/184) | gfs-utils | Update `gfs-utils` for NIMBUS | 🟣 Merged |
| [#5475](https://github.com/NOAA-EMC/global-workflow/pull/5475) | global-workflow | [port/gfs.v17_nimbus] Update Scripts to RUN C96C48mx500_S2SW_cyc_gfs | ⬜ Draft |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| gfs-utils (gfsv17_build branch) | Revert "Remove rdbfmsua build logic and related checks from CMake and bu… · Revert "Remove obsolete files related to the rdbfmsua project, including… |
| global-workflow (nimbus_case_tests branch) | [port/gfs.v17_nimbus] Enable running jobs on NIMBUS (#5444) · Nimbus: fix ENSMEM checks and update run versions, FSYNC and docs · Build UFS with APP=S2SW and only the coupled CCPP suite |
| global-workflow (nimbus_cycle_case branch) | [port/gfs.v17_nimbus] Enable running jobs on NIMBUS (#5444) · [port/gfs.v17_nimbus] fix ENSMEM checks and update run versions, FSYNC a… · Update module loading for Nimbus and remove unused ICS directory |
| global-workflow (nimbus_fix_c48_atm branch) | Keep only files needed to run stage_ic for C48 ATM on Nimbus · Add guide for running stage_ic for C48 ATM on Nimbus · Write stage_ic C48 ATM outputs to /lfs-c1b/global_workflow_exp_data/<use… |
| GDASApp (nimbus_v17_compute_build branch) | Use ecmwf-atlas/0.44.1 in nimbus.intel.lua for compute-node builds · Revert "Use ecmwf-atlas/0.44.1 in nimbus.intel.lua for compute-node buil… |

### 💾 Work Summary
Merged updates in the global-workflow repository to enhance support for running jobs on the NIMBUS platform, which included fixing ENSMEM checks and updating run versions, as detailed in [#5465](https://github.com/NOAA-EMC/global-workflow/pull/5465). Additionally, initial validation of workflow jobs on NIMBUS was achieved through [#5444](https://github.com/NOAA-EMC/global-workflow/pull/5444), establishing a specific environment and providing necessary testing scripts. In the gfs-utils repository, support for the Nimbus machine and module setup was integrated, including the addition of a new configuration file for IntelLLVM handling as seen in [#184](https://github.com/NOAA-EMC/gfs-utils/pull/184). Ongoing work in branches focuses on refining the build logic and ensuring compatibility with Nimbus, while preparations for running specific cases are also in progress.

---

## Week of 11/23/2026-11/27/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5428](https://github.com/NOAA-EMC/global-workflow/pull/5428) | global-workflow | [port/gfs.v17] Remove GEMPAK-dependent rdbfmsua build | 🟢 Open |
| [#184](https://github.com/NOAA-EMC/gfs-utils/pull/184) | gfs-utils | Update `gfs-utils` for NIMBUS | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| gfs-utils (gfsv17_build branch) | Remove obsolete files related to the rdbfmsua project, including README,… · Remove rdbfmsua build logic and related checks from CMake and build scri… |
| gfs-utils (gfsv17_build0 branch) | Remove obsolete files related to the rdbfmsua project, including README,… · Remove rdbfmsua build logic and related checks from CMake and build scri… |
| global-workflow (gfsv17_nimbus_gfs_utils branch) | Fix branch name for gfs_utils submodule in .gitmodules · Update .gitignore to include additional file types and improve clarity |
| global-workflow (nimbus_fix_c48_atm branch) | Add Nimbus support: update host configurations and add nimbus.yaml · Update Ursa GCS transfer documentation: add checks for scratch quota and… · Update Ursa GCS transfer documentation: enhance data descriptions and ad… |

### 💾 Work Summary
Merged changes in the [global-workflow](https://github.com/NOAA-EMC/global-workflow/pull/5428) repository to eliminate the GEMPAK-dependent build of `rdbfmsua.x`, streamlining the project by removing unnecessary dependencies. Continued enhancements in [gfs-utils](https://github.com/NOAA-EMC/gfs-utils/pull/184) by adding support for the Nimbus machine, including the creation of a dedicated configuration file that specifies paths and package versions. Additionally, obsolete files related to the `rdbfmsua` project were removed from the codebase, which included outdated README files and Fortran source code, thereby improving clarity and maintainability. On the configuration side, updates were made to the `.gitignore` file to include additional file types, enhancing the overall organization of the project. PRs were reviewed, including comments on [#5391](https://github.com/NOAA-EMC/global-workflow/pull/5391), contributing to ongoing discussions.

---

## Week of 11/16/2026-11/20/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5410](https://github.com/NOAA-EMC/global-workflow/pull/5410) | global-workflow | [port/v17] Update `gfs-utils` for NIMBUS | 🟣 Merged |
| [#184](https://github.com/NOAA-EMC/gfs-utils/pull/184) | gfs-utils | Update `gfs-utils` for NIMBUS | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (ecflow_highres branch) | Add staging support for marine and prep/analysis tasks in ecflow setup |
| global-workflow (nimbus_gfsv17 branch) | add module files · Add Nimbus as a separate build platform · Source Intel oneAPI vars.sh and detect Nimbus by hostname |
| global-workflow (set_nimbus branch) | add env files · correct module files · change host |

### 💾 Work Summary
Merged updates to the `gfs-utils` submodule in [#5410](https://github.com/NOAA-EMC/global-workflow/pull/5410), successfully porting dev/gfs.v17 to NIMBUS. In parallel, work continued on the branch global-workflow/ecflow_highres to add staging support for marine and prep/analysis tasks within the ecflow setup. Additionally, the global-workflow/nimbus_gfsv17 branch saw the addition of module files and the implementation of Nimbus as a separate build platform, which includes sourcing Intel oneAPI vars.sh and detecting Nimbus by hostname. On the configuration side, progress was made in the global-workflow/set_nimbus branch by adding environment files, correcting module files, and making necessary host changes. This week also included the review and approval of PR [#5374](https://github.com/NOAA-EMC/global-workflow/pull/5374), contributing to ongoing improvements in the project.

---

## Week of 11/9/2026-11/13/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5379](https://github.com/NOAA-EMC/global-workflow/pull/5379) | global-workflow | [dev/gfs.v17] Move enkfgdas forecast triggers to per-member tasks | 🟣 Merged |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (ecflow_highres branch) | Improve cycle selection logic in ecflow setup script: automatically sele… · Refactor ecflow setup script: enhance step descriptions, add cycle selec… · Enhance ecflow server setup: improve host detection, add error handling,… |
| global-workflow (gfsv17-trigger-change branch) | Implement code changes to enhance functionality and improve performance |

### 💾 Work Summary
Merged changes in [#5379](https://github.com/NOAA-EMC/global-workflow/pull/5379), which relocated the enkfgdas forecast triggers to individual member tasks within the analysis recenter, gcycle, and regrid processes. This adjustment involved updating the paths in `ecf/defs/gfs_prod.def` to enhance task organization. In parallel, work continues on the branch global-workflow/ecflow_highres, focusing on improving cycle selection logic in the ecflow setup script. Enhancements include automatic selection of the first cycle when none is provided, as well as refined step descriptions and added options for cycle selection and data staging. Additionally, efforts on the global-workflow/gfsv17-trigger-change branch aim to implement code changes that will boost functionality and performance. A PR review for [#5375](https://github.com/NOAA-EMC/global-workflow/pull/5375) was completed and approved this week.

---

## Week of 11/2/2026-11/6/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302) | global-workflow | Add ecFlow suite generator for GFS forecast-only (C48 ATM) | 🟣 Merged |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (ecflow_highres branch) | Add GFS File Service Manager scripts for atmospheric and oceanic workflo… · Add JGLOBAL_FORECAST_MANAGER and exglobal_fcst_manager scripts for forec… · Add JGLOBAL_MARINE_OBS_DUMP and exglobal_marine_obs_dump.py scripts for … |

### 💾 Work Summary
Merged a new ecFlow suite generator designed to align with the Rocoto architecture for GFS forecast-only workflows in the global-workflow repository, as detailed in PR [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302). This addition enhances the functionality of the system by providing structured methods for task management through `EcFlowTasks` and `GFSEcFlowTasks`. In parallel, work continues on the branch global-workflow/ecflow_highres, focusing on the development of GFS File Service Manager scripts to support both atmospheric and oceanic workflows. This includes the implementation of scripts for forecast management and marine observation processing, which are essential for improving operational efficiency and data handling in the forecasting process.

---

## Week of 10/26/2026-10/30/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302) | global-workflow | Add ecFlow suite generator for GFS forecast-only (C48 ATM) | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/c48_ecflow_gaea branch) | docs: Add explicit build and link prerequisites to ecFlow README · docs: Add Step 3 - Build and Link section to ecFlow README · docs: Move Day-to-Day Operations to final section with build/link verifi… |
| global-workflow (feature/c48_gefs_test branch) | Update README.md to clarify workflow component build and linking steps · Revise README.md to clarify workflow component build and linking steps · Revise README.md to streamline day-to-day operations and quick reference… |
| global-workflow (feature/ecflow-c48-atm branch) | docs: Add explicit build and link prerequisites to ecFlow README · docs: Add Step 3 - Build and Link section to ecFlow README · docs: Move Day-to-Day Operations to final section with build/link verifi… |

### 💾 Work Summary
Merged a new ecFlow suite generator for GFS forecast-only workflows, which aligns with the existing Rocoto architecture, in PR [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302). Documentation updates were made to enhance the ecFlow README by adding explicit build and link prerequisites, as well as a new section detailing the build and link process. Additionally, the Day-to-Day Operations section was reorganized to improve clarity and verification steps were included. In parallel, work on the branch global-workflow/feature/c48_ecflow_gaea continued, focusing on similar documentation enhancements. Updates were also made to the README in the branch global-workflow/feature/c48_gefs_test to clarify workflow component build and linking steps, streamlining the day-to-day operations for users. PR [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302) was reviewed with comments provided to improve the implementation.

---

## Week of 10/19/2026-10/23/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302) | global-workflow | Add ecFlow suite generator for GFS forecast-only (C48 ATM) | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/c48_gefs_test branch) | Rename dev/workflow/ecflow to ecflowgw to avoid shadowing the ecFlow Pyt… · Add GEFS test case YAML files and update documentation for ecFlow integr… · Add cycle management and trigger resolution for GFS ecFlow suite |
| global-workflow (feature/ecflow-c48-atm branch) | Rename dev/workflow/ecflow to ecflowgw to avoid shadowing the ecFlow Pyt… |

### 💾 Work Summary
Merged a new ecFlow suite generator for GFS forecast-only workflows in [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302), designed to align with the existing Rocoto architecture. Continued work on renaming the development directory from `dev/workflow/ecflow` to `ecflowgw` to prevent conflicts with the ecFlow Python API. In parallel, added GEFS test case YAML files and updated documentation to enhance ecFlow integration. Cycle management and trigger resolution for the GFS ecFlow suite were also incorporated into this branch. Additionally, reviewed PR [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302) and provided comments to support further improvements. This week’s efforts focused on enhancing the functionality and organization within the global-workflow repository.

---

## Week of 10/12/2026-10/16/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302) | global-workflow | Add ecFlow suite generator for GFS forecast-only (C48 ATM) | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/c48_ecflow_gaea branch) | Add automatic ecFlow server management and documentation · Enhance C48_ATM ecFlow test for Gaea C6 compatibility and improve enviro… |
| global-workflow (feature/c48_gefs_test branch) | Add GFS cycled ecFlow suite support and update forecast-only suite · Enhance family determination logic in ecFlow classes and update module l… |
| global-workflow (feature/ecflow-c48-atm branch) | Remove C48_ATM_ecflow.yaml configuration file · Add C48_ATM_ecflow.yaml configuration and update related documentation · Update usage instructions for load_ecflow_case.py to include alternative… |

### 💾 Work Summary
Merged a new ecFlow suite generator into the global-workflow repository, designed to replicate the Rocoto architecture for GFS forecast-only workflows, as seen in PR [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302). On the configuration side, removed the outdated C48_ATM_ecflow.yaml file and added a new configuration file, updating related documentation to reflect these changes. Enhanced the usage instructions for load_ecflow_case.py to allow for alternative YAML paths, improving flexibility. Additionally, refactored the ecFlow setup to reduce dependencies on environment variables and streamlined server discovery processes. In parallel, ongoing work on the branch global-workflow/feature/c48_ecflow_gaea focuses on automatic ecFlow server management and improving compatibility with Gaea C6, while another branch aims to support GFS cycled ecFlow suites and enhance family determination logic.

---

## Week of 10/5/2026-10/9/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302) | global-workflow | Add ecFlow suite generator for GFS forecast-only (C48 ATM) | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/c48_gefs_test branch) | fix(gfs_cycled): Update task names handling to conditionally include arc… · fix(gfs_cycled): update task names to conditionally include 'earc_tars' · feat(ecflow): Enable arch_tars on Ursa in the C48_ATM_ecflow test |
| global-workflow (feature/ecflow-c48-atm branch) | fix(gfs_cycled): update task names to conditionally include 'earc_tars' · feat(ecflow): Enable arch_tars on Ursa in the C48_ATM_ecflow test · fix(ecflow): update YAML reference to use gfs_defaults_ci.yaml and remov… |

### 💾 Work Summary
Merged updates to the ecFlow suite generator in the global-workflow repository, enhancing GFS forecast-only workflows to align with the Rocoto architecture. Improvements included enabling archiving tasks on Ursa for the C48_ATM test and updating task names to conditionally include archiving options. Additionally, configurations were refined by updating YAML references to utilize the latest defaults and removing obsolete files. In parallel, significant refactoring took place, including renaming tasks for clarity and removing unnecessary scripts. A new function was introduced to validate host compatibility, further streamlining workflow management. Reviewed and approved PR [#5328](https://github.com/NOAA-EMC/global-workflow/pull/5328), contributing to ongoing enhancements in the project. Work continues on branches focused on further refining task handling and configurations for the C48_GEFS test.

---

## Week of 9/28/2026-10/2/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302) | global-workflow | Add ecFlow suite generator for GFS forecast-only (C48 ATM) | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/c48_gefs_test branch) | fix(ecflow): Consolidate Slurm configuration into dedicated header file · fix(ecflow): Remove hardcoded ecFlow server connection settings from sui… · refactor(ecflow): Reorganize scripts and headers into category-based dir… |
| global-workflow (feature/ecflow-c48-atm branch) | fix(ecflow): Consolidate Slurm configuration into dedicated header file · fix(ecflow): Remove hardcoded ecFlow server connection settings from sui… · refactor(ecflow): Reorganize scripts and headers into category-based dir… |

### 💾 Work Summary
Merged changes in the [global-workflow](https://github.com/NOAA-EMC/global-workflow) repository to enhance the ecFlow suite generator for GFS forecast-only workflows. This update introduces a generator that aligns with the Rocoto architecture, allowing for improved task management. On the configuration side, consolidated Slurm settings into a dedicated header file and removed hardcoded server connection details from the suite definition. Refactoring efforts reorganized scripts and headers into a more intuitive directory structure, improving overall maintainability. Additionally, documentation was updated to provide clearer guidance on setup and troubleshooting, including specific instructions for Ursa nodes. Two issues were opened this week, focusing on the C48 ATM forecast-only test and the ecFlow suite generator, which will further refine the workflow processes in the project. Comments were also provided on PR [#5302](https://github.com/NOAA-EMC/global-workflow/pull/5302) during the review process.

---

## Week of 9/21/2026-9/25/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
_No pull requests this week._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/c48_gefs_test branch) | feat(ecflow): Add C48_ATM ecFlow suite with task mappings and triggers · refactor(ecflow): Restructure task definitions into modular factory patt… · feat(ecflow): Add CLI overrides for pslot, expdir, and comroot |
| global-workflow (feature/ecflow-c48-atm branch) | feat(ecflow): Add C48_ATM ecFlow suite with task mappings and triggers · refactor(ecflow): Restructure task definitions into modular factory patt… · feat(ecflow): Add CLI overrides for pslot, expdir, and comroot |

### 💾 Work Summary
In-progress work on the branch global-workflow/feature/c48_gefs_test involved adding the C48_ATM ecFlow suite, complete with task mappings and triggers. Refactoring efforts focused on restructuring task definitions into a modular factory pattern, enhancing maintainability and scalability. Additionally, command-line interface overrides for parameters such as pslot, expdir, and comroot were introduced to improve user flexibility. In parallel, similar enhancements were made in the branch global-workflow/feature/ecflow-c48-atm, ensuring consistency across both branches. A review of PR [#185](https://github.com/NOAA-EMC/MOM6/pull/185) was conducted, which involved commenting on a refactor of the ufs-wm output log feature, aimed at improving logging functionality within the MOM6 repository. This week’s efforts contributed significantly to the ongoing development and refinement of the project.

---

## Week of 9/14/2026-9/18/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5275](https://github.com/NOAA-EMC/global-workflow/pull/5275) | global-workflow | (develop) Apply consistent ecf, J-Job, and ex-script naming | 🟣 Merged |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/ci-hist_init branch) | chore(ctests): rename wave prep directory to init across test cases |
| global-workflow (feature/ecf-jjob branch) | Add dtn module type and guard module reset on Gaea C6 · Update ush/module-setup.sh |
| global-workflow (feature/ecflow-c48-atm branch) | chore(ecflow): Add ECF scripts and workflow utilities for GFS forecastin… · fix(ecflow): Escape printf format string in atmos_prod.ecf · feat(ecflow): Add cleanup status tracking and conditional experiment ove… |
| global-workflow (feature/ecflow-test branch) | feat(c96): Add C96 S2SW workflow configuration and ECF scripts · feat(c96): Update C96 S2SW workflow for Ursa/Slurm migration · feat(ursa): Add suite deletion before loading in bootstrap workflow |

### 💾 Work Summary
Merged a pull request in the global-workflow repository that established consistent naming conventions for ecFlow scripts, J-Jobs, and ex-scripts, addressing an EE2 requirement for the GFS package, as detailed in [#5275](https://github.com/NOAA-EMC/global-workflow/pull/5275). In parallel, work continued on the branch global-workflow/feature/ci-hist_init, which involved renaming the wave preparation directory to "init" across various test cases. Additionally, enhancements were made on the global-workflow/feature/ecf-jjob branch by adding a dtn module type and implementing a guard for module resets on Gaea C6, along with updates to the module setup script. New ECF scripts and workflow utilities for GFS forecasting were introduced on the global-workflow/feature/ecflow-c48-atm branch, while the global-workflow/feature/ecflow-test branch saw the addition of C96 S2SW workflow configurations and improvements for Ursa/Slurm migration.

---

## Week of 9/7/2026-9/11/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5266](https://github.com/NOAA-EMC/global-workflow/pull/5266) | global-workflow | (develop) Align AWIPS forecast-hour fanout and clean up GSI diagnostic staging | 🟣 Merged |
| [#5264](https://github.com/NOAA-EMC/global-workflow/pull/5264) | global-workflow | (develop) Remove tropical cyclone relocation from the tropcy QC job | 🟣 Merged |
| [#5275](https://github.com/NOAA-EMC/global-workflow/pull/5275) | global-workflow | (develop) Apply consistent ecf, J-Job, and ex-script naming | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bugfix/gaeac6-dtn branch) | chore: Convert job script filenames to lowercase and add extensions · Add dtn module type and guard module reset on Gaea C6 |
| global-workflow (feature/ecf-jjob branch) | chore: Convert job script filenames to lowercase and add extensions |
| global-workflow (feature/ecf-jjob-copy branch) | chore: Convert job script filenames to lowercase and add extensions · Adopt gfs.v17 ecFlow scripts with per-job module loading |

### 💾 Work Summary
Merged changes in the global-workflow repository to align the AWIPS forecast-hour fanout and streamline GSI diagnostic staging through PR [#5266](https://github.com/NOAA-EMC/global-workflow/pull/5266). Additionally, removed hurricane relocation logic from the tropical cyclone QC job, as detailed in PR [#5264](https://github.com/NOAA-EMC/global-workflow/pull/5264). In parallel, work continued on several branches to standardize job script filenames by converting them to lowercase and adding necessary extensions. This effort is part of the ongoing enhancements in the global-workflow repository, with branches such as global-workflow/bugfix/gaeac6-dtn and global-workflow/feature/ecf-jjob actively addressing these improvements. PRs were also reviewed, including an approval for [#5256](https://github.com/NOAA-EMC/global-workflow/pull/5256) and comments provided on another related submission.

---

## Week of 8/31/2026-9/4/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5260](https://github.com/NOAA-EMC/global-workflow/pull/5260) | global-workflow | (develop) Remove CDATE variable, harden JTWC bulletin handling, and add fake DBN alert stub | 🟣 Merged |
| [#5257](https://github.com/NOAA-EMC/global-workflow/pull/5257) | global-workflow | (develop) DBN alert restructuring and fixes from dev/gfs.v17 | 🟣 Merged |
| [#5225](https://github.com/NOAA-EMC/global-workflow/pull/5225) | global-workflow | (dev/gfs.v17) Minimize module loading for GFS product (atmos/ice/ocean) ecf scripts | 🟣 Merged |
| [#5266](https://github.com/NOAA-EMC/global-workflow/pull/5266) | global-workflow | (develop) Align AWIPS forecast-hour fanout and clean up GSI diagnostic staging | ⬜ Draft |
| [#5264](https://github.com/NOAA-EMC/global-workflow/pull/5264) | global-workflow | (develop) Remove tropical cyclone relocation from the tropcy QC job | ⬜ Draft |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/CDATE_and_JTWC branch) | chore: Remove CDATE environment variable usage across workflows · feat(dbn_alert): Add fake DBN alert stub for development and testing · chore: Standardize date variable naming across verification jobs |
| global-workflow (feature/dev-dbn-cdate branch) | fix: Remove legacy DBN alerts and fix shell script bugs · fix: Re-enable DBN alerts and SENDDBN configuration for GFS jobs · feat(dbn): Add fake dbn_alert stub and enable DBN configuration for GFS |
| global-workflow (feature/gsi-awips branch) | feat(awips,diag): Add AWIPS-specific forecast hour configuration and dia… |
| global-workflow (feature/reloc branch) | refactor: Simplify tropical cyclone QC job naming and remove relocation … |

### 💾 Work Summary
Merged several pull requests in the global-workflow repository, including the removal of the CDATE variable and enhancements to JTWC bulletin handling, which also introduced a fake DBN alert stub for testing purposes in [#5260](https://github.com/NOAA-EMC/global-workflow/pull/5260). Continued with restructuring and fixes for DBN alerts, improving the overall functionality as seen in [#5257](https://github.com/NOAA-EMC/global-workflow/pull/5257). On the configuration side, work was done to minimize module loading in GFS product generation scripts, addressing issues referenced in [#5225](https://github.com/NOAA-EMC/global-workflow/pull/5225). In parallel, ongoing efforts in the branch global-workflow/feature/CDATE_and_JTWC focused on standardizing date variable naming and enhancing DBN alert configurations. Additionally, a review was conducted for PR [#5182](https://github.com/NOAA-EMC/global-workflow/pull/5182), which received approval.

---

## Week of 8/24/2026-8/28/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
_No pull requests this week._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/gfsv17-fsm branch) | feat(exglobal_fcst_fsm.sh): refactor FSM scan/release logic into shared … · refactor(exglobal_fcst_fsm.sh): improve code formatting and documentatio… · refactor(exglobal_fcst_fsm.sh): remove prep workflow logic and simplify … |

### 💾 Work Summary
Refactoring efforts on the branch global-workflow/feature/gfsv17-fsm focused on enhancing the FSM scan and release logic by consolidating it into a shared function. Improvements were made to code formatting and documentation clarity, which will facilitate future maintenance. Additionally, unnecessary preparation workflow logic was removed, simplifying the overall FSM structure. In parallel, a review of PR [#5232](https://github.com/NOAA-EMC/global-workflow/pull/5232) took place, which involved updating modules related to wave jobs and forecasts in the dev/gfs.v17 branch. Feedback was provided to ensure the changes align with project standards and enhance functionality. Overall, the week was productive, with significant strides made in both code quality and collaborative review processes.

---

## Week of 8/17/2026-8/21/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5210](https://github.com/NOAA-EMC/global-workflow/pull/5210) | global-workflow | (dev/gfs.v17) Fix OCN product table lstop sentinel using FCST_SEGMENTS | 🟣 Merged |
| [#5225](https://github.com/NOAA-EMC/global-workflow/pull/5225) | global-workflow | (dev/gfs.v17) Minimize module loading for GFS product (atmos/ice/ocean) ecf scripts | ⬜ Draft |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bug/gfsv17-forecast-FHMAX branch) | fix(ush/forecast_postdet.sh): Simplify MOM6 final forecast hour extracti… |
| global-workflow (feature/gfsv17-module-atmos_prod branch) | chore(dev): refactor module loading output to use version variables · chore(gfs/atmos): parameterize cfp and cray-pals module versions · chore(atmos/npoess): update ve module loading to use versioned variable |
| global-workflow (feature/gfsv17-module-awips branch) | chore(dev): refactor module loading output to use version variables · chore(gfs/atmos): parameterize cfp and cray-pals module versions · chore(atmos/npoess): update ve module loading to use versioned variable |

### 💾 Work Summary
Merged a fix in [#5210](https://github.com/NOAA-EMC/global-workflow/pull/5210) that corrected the OCN product table's sentinel filename issue, which had caused the forecast manager OCN rank to stall. Continued refining module loading across various scripts to enhance efficiency, including parameterizing module versions and streamlining dependencies in multiple atmos and gempak scripts. In parallel, ongoing work in the branch global-workflow/bug/gfsv17-forecast-FHMAX focuses on simplifying the extraction process for the final forecast hour in the MOM6 model. Additionally, progress is being made in two feature branches aimed at further refining module loading outputs and versioning. Reviewed and approved PR [#5215](https://github.com/NOAA-EMC/global-workflow/pull/5215), contributing to the overall improvement of the global-workflow repository.

---

## Week of 8/10/2026-8/14/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5201](https://github.com/NOAA-EMC/global-workflow/pull/5201) | global-workflow | [dev/gfs.v17] Retain per-product ATM dep logs in COM and Standardize Python/Perl interpreters | 🟣 Merged |
| [#5132](https://github.com/NOAA-EMC/global-workflow/pull/5132) | global-workflow | (dev/gfs.v17) Remove tropical cyclone relocation from the tropcy QC job | 🟣 Merged |
| [#5210](https://github.com/NOAA-EMC/global-workflow/pull/5210) | global-workflow | (dev/gfs.v17) Fix OCN product table lstop sentinel using FCST_SEGMENTS | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bug/gfsv17-forecast-FHMAX branch) | Modify last segment check for MOM6 output · Refactor final segment detection for MOM6 output · Implement conditional cleanup based on KEEPDATA |
| global-workflow (feature/gfsv17-module-awips branch) | (dev/gfs.v17) Remove tropical cyclone relocation from the tropcy QC job … · [dev/gfs.v17] Retain per-product ATM dep logs in COM and Standardize Pyt… · update modules and create a checker scripts |

### 💾 Work Summary
Merged changes in the global-workflow repository to retain per-product ATM dependency logs in COM, ensuring downstream jobs can verify product copying. Additionally, removed the tropical cyclone relocation from the tropcy QC job, which had been inactive due to hard-coded settings. Ongoing work in the branch global-workflow/bug/gfsv17-forecast-FHMAX focused on modifying the last segment check and refactoring final segment detection for MOM6 output. Implemented a conditional cleanup process based on the KEEPDATA setting to streamline operations. On the configuration side, updated the ecFlow host configuration in the setup guide and exported the KEEPDATA variable in the configuration template. An issue was opened regarding the OCN product table referencing an incorrect MOM6 log sentinel at the final forecast hour, highlighting areas for further improvement.

---

## Week of 8/3/2026-8/7/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5195](https://github.com/NOAA-EMC/global-workflow/pull/5195) | global-workflow | (dev/gfs.v17) Fix GDAS CICE history sentinel offset in forecast manager | 🟣 Merged |
| [#5134](https://github.com/NOAA-EMC/global-workflow/pull/5134) | global-workflow | (dev/gfs.v17) Clean up shared GSI diagnostic staging directory | 🟣 Merged |
| [#5201](https://github.com/NOAA-EMC/global-workflow/pull/5201) | global-workflow | [dev/gfs.v17] Retain per-product ATM dep logs in COM and Standardize Python/Perl interpreters | 🟢 Open |
| [#5132](https://github.com/NOAA-EMC/global-workflow/pull/5132) | global-workflow | (dev/gfs.v17) Remove tropical cyclone relocation from the tropcy QC job | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bug/gfsv17-ocean_logs branch) | feat(forecast_manager): Standardize variable naming and improve error ha… · revert when done · fix(forecast_postdet): Update CICE sentinel log offset calculation for I… |
| global-workflow (feature/gfsv17-fcst-atmos branch) | feat(forecast_manager): enhance error handling and add size validation |
| global-workflow (feature/gfsv17-reloc branch) | (dev/gfs.v17) Clean up shared GSI diagnostic staging directory (#5134) · (dev/gfs.v17) Fix GDAS CICE history sentinel offset in forecast manager … |
| global-workflow (feature/gfsv17-remove_deps branch) | (dev/gfs.v17) Clean up shared GSI diagnostic staging directory (#5134) · (dev/gfs.v17) Fix GDAS CICE history sentinel offset in forecast manager … · chore(forecast_atm_barrier.sh): Add comprehensive inline documentation |

### 💾 Work Summary
Merged 2 PRs in global-workflow, including (dev/gfs.v17) fix gdas cice history sentinel offset in forecast manage and (dev/gfs.v17) clean up shared gsi diagnostic staging directory. Continued work on PR [#5201](https://github.com/NOAA-EMC/global-workflow/pull/5201) in global-workflow, [dev/gfs.v17] Retain per-product ATM dep logs in COM and Sta. Continued work on PR [#5132](https://github.com/NOAA-EMC/global-workflow/pull/5132) in global-workflow, (dev/gfs.v17) Remove tropical cyclone relocation from the tr. Continued work on the bug/gfsv17-ocean_logs branch in global-workflow, focusing on feat(forecast_manager): standardize variable naming and improve error . Continued work on the feature/gfsv17-fcst-atmos branch in global-workflow, focusing on feat(forecast_manager): enhance error handling and add size validation. Reviewed and commented on PRs [#5205]().

---

## Week of 7/27/2026-7/31/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5153](https://github.com/NOAA-EMC/global-workflow/pull/5153) | global-workflow | (dev/gfs.v17) ci: GFS-only CI profile for dev/gfs.v17 (exclude GEFS/GCAFS/SFS) | 🟣 Merged |
| [#2183](https://github.com/NOAA-EMC/GDASApp/pull/2183) | GDASApp | Remove `config.com` dependency from GDASApp | 🟣 Merged |
| [#5068](https://github.com/NOAA-EMC/global-workflow/pull/5068) | global-workflow | (dev/gfs.v17) Remove `config.com` dependency from Global Workflow | 🟣 Merged |
| [#4984](https://github.com/NOAA-EMC/global-workflow/pull/4984) | global-workflow | (dev/gfs.v17) Extend Forecast Manager to GDAS and enkfGDAS Forecasts | 🟣 Merged |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bug/gfsv17-ocean_logs branch) | (dev/gfs.v17) Extend Forecast Manager to GDAS and enkfGDAS Forecasts (#4… · (dev/gfs.v17) Remove `config.com` dependency from Global Workflow (#5068… · (dev/gfs.v17) ci: GFS-only CI profile for dev/gfs.v17 (exclude GEFS/GCAF… |
| global-workflow (feature/gfsv17-build branch) | ci: Skip GEFS and GCAFS cases on all hosts for GFS-v17 branch · (dev/gfs.v17) Extend Forecast Manager to GDAS and enkfGDAS Forecasts (#4… · (dev/gfs.v17) Remove `config.com` dependency from Global Workflow (#5068… |
| global-workflow (feature/gfsv17-config-com branch) | (dev/gfs.v17) Extend Forecast Manager to GDAS and enkfGDAS Forecasts (#4… · update gdas.cd |
| global-workflow (feature/gfsv17-fcst-atmos branch) | (dev/gfs.v17) Extend Forecast Manager to GDAS and enkfGDAS Forecasts (#4… · (dev/gfs.v17) Remove `config.com` dependency from Global Workflow (#5068… · fix(forecast_atm_barrier.sh): improve documentation and comments |
| global-workflow (feature/gfsv17-gsidiag branch) | (dev/gfs.v17) Extend Forecast Manager to GDAS and enkfGDAS Forecasts (#4… · (dev/gfs.v17) Remove `config.com` dependency from Global Workflow (#5068… · (dev/gfs.v17) ci: GFS-only CI profile for dev/gfs.v17 (exclude GEFS/GCAF… |
| global-workflow (feature/gfsv17-reloc branch) | (dev/gfs.v17) Extend Forecast Manager to GDAS and enkfGDAS Forecasts (#4… · (dev/gfs.v17) Remove `config.com` dependency from Global Workflow (#5068… · (dev/gfs.v17) ci: GFS-only CI profile for dev/gfs.v17 (exclude GEFS/GCAF… |
| global-workflow (feature/gfsv17-remove_deps branch) | (dev/gfs.v17) Extend Forecast Manager to GDAS and enkfGDAS Forecasts (#4… · (dev/gfs.v17) Remove `config.com` dependency from Global Workflow (#5068… · (dev/gfs.v17) ci: GFS-only CI profile for dev/gfs.v17 (exclude GEFS/GCAF… |
| GDASApp (release/gfs.v17 branch) | Remove `config.com` dependency from GDASApp (#2183) |

### 💾 Work Summary
Merged 4 PRs in GDASApp, global-workflow, including (dev/gfs.v17) ci: gfs-only ci profile for dev/gfs.v17 (exclude gefs/gc and remove `config.com` dependency from gdasapp. Continued work on the bug/gfsv17-ocean_logs branch in global-workflow, focusing on (dev/gfs.v17) extend forecast manager to gdas and enkfgdas forecasts (. Continued work on the feature/gfsv17-build branch in global-workflow, focusing on ci: skip gefs and gcafs cases on all hosts for gfs-v17 branch. Reviewed and commented on PRs [#5134]().

---

## Week of 7/20/2026-7/24/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5134](https://github.com/NOAA-EMC/global-workflow/pull/5134) | global-workflow | Clean up shared GSI diagnostic staging directory | 🟢 Open |
| [#5132](https://github.com/NOAA-EMC/global-workflow/pull/5132) | global-workflow | (dev/gfs.v17) Remove tropical cyclone relocation from the tropcy QC job | 🟢 Open |
| [#5068](https://github.com/NOAA-EMC/global-workflow/pull/5068) | global-workflow | (dev/gfs.v17) Remove `config.com` dependency from Global Workflow | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/gfsv17-build branch) | ci: Remove GEFS/GCAFS cases and update build target for GFS-v17 profile · chore(build): Remove GEFS/SFS/GCAFS components from "all" build target |
| global-workflow (feature/gfsv17-config-com branch) | chore(jobs,codeowners): update marine and snow analysis job configs |
| global-workflow (feature/gfsv17-gsidiag branch) | revert after testing · Set KEEP_TEMP_DIAGS to 'NO' · Change KEEP_TEMP_DIAGS to 'NO' in config.ediag |
| global-workflow (feature/gfsv17-reloc branch) | chore(wave): Remove trailing newline from bulletin generation script · chore(gfsv17): Update realtime test configuration and wave bulletin gene… · chore(gfsv17): Update s2sw_realtime test configuration |

### 💾 Work Summary
Worked on cleaning up the shared GSI diagnostic staging directory in [#5134](https://github.com/NOAA-EMC/global-workflow/pull/5134) and removing tropical cyclone relocation from the tropcy QC job in [#5132](https://github.com/NOAA-EMC/global-workflow/pull/5132). Focused on eliminating the `config.com` dependency from the Global Workflow in [#5068](https://github.com/NOAA-EMC/global-workflow/pull/5068). In-progress work in the global-workflow repository included removing GEFS/GCAFS cases and updating the build target for the GFS-v17 profile, along with various updates to job configurations and diagnostic settings. Reviewed and approved PR [#5125]() related to the global-workflow.

---

## Week of 7/13/2026-7/17/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5112](https://github.com/NOAA-EMC/global-workflow/pull/5112) | global-workflow | (develop) Rename GDAS/ENKFGDAS ocean output prefix from ocn_da to ocn | 🟣 Merged |
| [#76](https://github.com/NOAA-EMC/wxflow/pull/76) | wxflow | Add `copy_safe` action to FileHandler | 🟣 Merged |
| [#5094](https://github.com/NOAA-EMC/global-workflow/pull/5094) | global-workflow | (dev/gfs.v17) Align AWIPS 20km forecast-hour fanout with parm-file frequency | 🟣 Merged |
| [#5134](https://github.com/NOAA-EMC/global-workflow/pull/5134) | global-workflow | Clean up shared GSI diagnostic staging directory | ⬜ Draft |
| [#5132](https://github.com/NOAA-EMC/global-workflow/pull/5132) | global-workflow | Remove tropical cyclone relocation from the tropcy QC job | ⬜ Draft |
| [#2183](https://github.com/NOAA-EMC/GDASApp/pull/2183) | GDASApp | Remove `config.com` dependency from GDASApp | 🟢 Open |
| [#5068](https://github.com/NOAA-EMC/global-workflow/pull/5068) | global-workflow | (dev/gfs.v17) Remove `config.com` dependency from Global Workflow | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/dev-awips branch) | feat(gfs): Add AWIPS-specific forecast hour configuration |
| global-workflow (feature/gfsv17-config-com branch) | docs(com_paths): simplify module docstring |
| global-workflow (feature/gfsv17-gsidiag branch) | fix(remove_temp_diags.sh): Make flag comparison case-insensitive and imp… · fix(archive): Update copy operation to use safe mode in expdir.yaml · test(gsidiag): Add instrumentation for cleanup verification |
| global-workflow (feature/gfsv17-reloc branch) | feat(tropcy): consolidate tropical cyclone QC, remove relocation process… · revert once testing complete · revert once the testing done |
| GDASApp (feature/gfsv17-gdas_config_com branch) | refactor(snow): Rename path variable for clarity in snow analysis config |

### 💾 Work Summary
Merged several pull requests in the global-workflow repository, including renaming the GDAS/ENKFGDAS ocean output prefix and aligning AWIPS 20km forecast-hour fanout with parm-file frequency. Added a `copy_safe` action to the FileHandler in wxflow. Continued work on various branches in global-workflow, focusing on AWIPS-specific forecast hour configuration and simplifying module documentation. Addressed issues related to duplicated scan/release blocks in the workflow. Reviewed and commented on pull requests, including [#5132](https://github.com/NOAA-EMC/global-workflow/pull/5132) and [#5125](https://github.com/NOAA-EMC/global-workflow/pull/5125).

---

## Week of 7/6/2026-7/10/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5087](https://github.com/NOAA-EMC/global-workflow/pull/5087) | global-workflow | Remove hard-coded paths from `obsprep/obsdb` | 🟣 Merged |
| [#5112](https://github.com/NOAA-EMC/global-workflow/pull/5112) | global-workflow | (develop) Rename GDAS/ENKFGDAS ocean output prefix from ocn_da to ocn | 🟢 Open |
| [#76](https://github.com/NOAA-EMC/wxflow/pull/76) | wxflow | Add `copy_safe` action to FileHandler | 🟢 Open |
| [#5094](https://github.com/NOAA-EMC/global-workflow/pull/5094) | global-workflow | (dev/gfs.v17) Align AWIPS 20km forecast-hour fanout with parm-file frequency | 🟢 Open |
| [#5068](https://github.com/NOAA-EMC/global-workflow/pull/5068) | global-workflow | (dev/gfs.v17) Remove `config.com` dependency from Global Workflow | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/dev-ocn-logs branch) | fix(ufs): Remove "_da" suffix from MOM6 ocean output filenames |
| global-workflow (feature/gfsv17-awips branch) | Remove hard-coded paths from `obsprep/obsdb` (#5087) · feat(gfs/awips): Add FHOUT_HF_GFS_AWIPS override for high-frequency outp… · feat(gfs/awips): Add FHOUT_GFS_AWIPS and FHMAX_HF_GFS_AWIPS overrides |
| global-workflow (feature/gfsv17-config-com branch) | Remove hard-coded paths from `obsprep/obsdb` (#5087) · refactor: remove unused RTOFS and TCVITAL COM template variables |
| global-workflow (feature/gfsv17-gsidiag branch) | Remove hard-coded paths from `obsprep/obsdb` (#5087) · feat(gsidiag): Add temporary diagnostic cleanup with retention policy · feat(gsidiag): Remove unit test and streamline diagnostic cleanup logic |
| wxflow (feature/cpsafe branch) | feat(fsutils): Add cpfs function for safe atomic file copy operations · refactor(fsutils): Move cpfs implementation to FileHandler._safe_cp · test: Remove copy_safe test cases |

### 💾 Work Summary
Removed hard-coded paths from `obsprep/obsdb` in [#5087](https://github.com/NOAA-EMC/global-workflow/pull/5087) to enhance configurability. Continued work in the global-workflow repository on renaming GDAS/ENKFGDAS ocean output prefixes and aligning AWIPS forecast-hour fanout with parameter file frequency, with several related tasks in progress. In wxflow, added a `copy_safe` action to `FileHandler` for improved file operations and refactored the implementation to enhance functionality. Reviewed [#5068](https://github.com/NOAA-EMC/global-workflow/pull/5068) to provide feedback on the removal of legacy configuration dependencies. Comprehensive testing and validation efforts were initiated for the new features in wxflow.

---

## Week of 6/29/2026-7/3/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5087](https://github.com/NOAA-EMC/global-workflow/pull/5087) | global-workflow | Remove hard-coded paths from `obsprep/obsdb` | 🟢 Open |
| [#2183](https://github.com/NOAA-EMC/GDASApp/pull/2183) | GDASApp | Remove `config.com` dependency from GDASApp | 🟢 Open |
| [#5068](https://github.com/NOAA-EMC/global-workflow/pull/5068) | global-workflow | (dev/gfs.v17) Remove `config.com` dependency from Global Workflow | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| GDASApp (feature/gfsv17-gdas_config_com branch) | update TMPL · Remove CRTM subproject from source directory · Refactor path variables in configuration files for clarity and consisten… |
| GDASApp (feature/gfsv17-gdas_config_com-2 branch) | update TMPL · Remove CRTM subproject from source directory |
| global-workflow (feature/gfsv17-config-com branch) | Refactor scripts to remove unnecessary imports and streamline COM templa… · update TMPL · remove crtm submodule |
| global-workflow (feature/gfsv17-hardcoded_files branch) | Refactor database initialization to use environment variable for DCOM di… · Update DCOMROOT environment variable handling in database initialization |

### 💾 Work Summary
Removed hard-coded paths from `obsprep/obsdb` in [#5087](https://github.com/NOAA-EMC/global-workflow/pull/5087), transitioning to environment variable loading. Continued efforts to eliminate the legacy `config.com` dependency in GDASApp through ongoing work in the branch GDASApp/feature/gfsv17-gdas_config_com, which included updating templates and refactoring path variables for clarity and consistency. In parallel, addressed similar changes in the global-workflow repository by working on the branch global-workflow/feature/gfsv17-config-com, focusing on script refactoring to streamline COM template handling and removing unnecessary imports. Progress was also made on database initialization refactoring to utilize environment variables for DCOM directory handling in the branch global-workflow/feature/gfsv17-hardcoded_files.

---

## Week of 6/22/2026-6/26/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5039](https://github.com/NOAA-EMC/global-workflow/pull/5039) | global-workflow | (dev/gfs.v17) Replace or Remove CDATE variable with PDY and cyc throughout codebase | 🟣 Merged |
| [#2183](https://github.com/NOAA-EMC/GDASApp/pull/2183) | GDASApp | Remove `config.com` dependency from GDASApp | 🟢 Open |
| [#5068](https://github.com/NOAA-EMC/global-workflow/pull/5068) | global-workflow | (dev/gfs.v17) Remove `config.com` dependency from Global Workflow | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/gfsv17-com branch) | (dev/gfs.v17) Replace or Remove CDATE variable with PDY and cyc througho… · Refactor COMIN_OBS variable assignment across multiple job scripts for c… |
| global-workflow (feature/gfsv17-config-com branch) | (dev/gfs.v17) Replace or Remove CDATE variable with PDY and cyc througho… · Refactor COM path templates: replace config.com with com_paths.py for be… · Remove nexus.fd submodule from index - not part of config-com feature |
| global-workflow (feature/gfsv17-hardcoded_files branch) | (dev/gfs.v17) Replace or Remove CDATE variable with PDY and cyc througho… |
| GDASApp (feature/gfsv17-gdas_config_com branch) | Update COM template variables in workflow scripts · Remove CRTM subproject from source directory · Remove gsibec subproject from source directory |

### 💾 Work Summary
Merged [#5039](https://github.com/NOAA-EMC/global-workflow/pull/5039) in global-workflow, which replaced internal usage of CDATE with ${PDY}${cyc} throughout the codebase. Worked on removing the legacy `config.com` dependency in both GDASApp and global-workflow, with ongoing efforts in branches global-workflow/feature/gfsv17-config-com and GDASApp/feature/gfsv17-gdas_config_com. Refactored COM path templates for better management and clarity, while also addressing submodule removals in global-workflow. Continued to refine variable assignments for consistency across job scripts in the global-workflow/feature/gfsv17-com branch.

---

## Week of 6/15/2026-6/19/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#5016](https://github.com/NOAA-EMC/global-workflow/pull/5016) | global-workflow | (dev/gfs.v17) Rename GDAS/ENKFGDAS ocean output prefix from `ocn_da` to `ocn` | 🟣 Merged |
| [#5039](https://github.com/NOAA-EMC/global-workflow/pull/5039) | global-workflow | Replace or Remove CDATE variable with PDY and cyc throughout codebase | 🟢 Open |
| [#5019](https://github.com/NOAA-EMC/global-workflow/pull/5019) | global-workflow | (dev/gfs.v17) Standardize ecf script module loads | ⬜ Draft |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/gfsv17-CDATE branch) | (dev/gfs.v17) Rename GDAS/ENKFGDAS ocean output prefix from `ocn_da` to … · refactor: Replace CDATE variable with PDY and cyc throughout codebase · docs: Remove trailing whitespace and CDATE variable from copilot-instruc… |
| global-workflow (feature/gfsv17-ecflow branch) | feat(gfs_v17): add gfs_v17_test ecFlow suite definition · feat(gfs_v17_test): simplify workflow by removing marine and snow famili… · fix(gfs_v17_test): correct trigger paths in forecast tasks |
| global-workflow (feature/gfsv17-modules branch) | chore(ecf): Standardize module loading across GDAS and GFS scripts · chore(ecf): Standardize module loading across enkfGDAS, GDAS, and GFS sc… · chore(ecf): Add ncdiag module loading to analysis scripts |

### 💾 Work Summary
Merged [#5016](https://github.com/NOAA-EMC/global-workflow/pull/5016), renaming the GDAS/ENKFGDAS ocean output prefix for consistency in file naming. Continued work in global-workflow on [#5039](https://github.com/NOAA-EMC/global-workflow/pull/5039) to replace CDATE with PDY and cyc throughout the codebase, streamlining internal references. In-progress tasks included standardizing module loads across various ecf scripts and enhancing the ecFlow suite definition for GFS v17. Reviewed [#5038](https://github.com/NOAA-EMC/global-workflow/pull/5038), providing feedback on the addition of MOM6 hourly output logs capability. Focused on improving code maintainability and ensuring alignment with project standards.

---

## Week of 6/8/2026-6/12/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4980](https://github.com/NOAA-EMC/global-workflow/pull/4980) | global-workflow | Add Forecast Manager Configs to `parm/config/gfs` | 🟣 Merged |
| [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) | global-workflow | [dev/gfs.v17] Forecast Manager: Real-Time Product Copy to COM with Adaptive, Component-Aware Segment Management | 🟣 Merged |
| [#4984](https://github.com/NOAA-EMC/global-workflow/pull/4984) | global-workflow | (dev/gfs.v17) Extend Forecast Manager to GDAS and enkfGDAS Forecasts | ⬜ Draft |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/gfsv17-configs branch) | [dev/gfs.v17] Forecast Manager: Real-Time Product Copy to COM with Adapt… · feat(config): Add forecast manager configuration and resources |
| global-workflow (feature/gfsv17-ecflow branch) | feat(c96): add C96_cycle.def ecFlow suite definition |
| global-workflow (feature/gfsv17-gfs_triggers branch) | [dev/gfs.v17] Forecast Manager: Real-Time Product Copy to COM with Adapt… · Add Forecast Manager Configs to `parm/config/gfs` (#4980) · fix(gfs): restrict ocean/ice history output to GFS runs and update wave … |

### 💾 Work Summary
Merged [#4980](https://github.com/NOAA-EMC/global-workflow/pull/4980) to add forecast manager configurations to `parm/config/gfs`, ensuring legacy paths were updated following [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907), which introduced a robust forecast manager for real-time product copying to COM. Continued work in the global-workflow repository on the branch feature/gfsv17-configs, focusing on enhancing the forecast manager configuration and resources. Progressed on the branch feature/gfsv17-ecflow by adding the C96_cycle.def ecFlow suite definition. Advanced tasks in the branch feature/gfsv17-gfs_triggers, which included restricting ocean/ice history output to GFS runs and updating wave task triggers. Reviewed PRs [#4984](https://github.com/NOAA-EMC/global-workflow/pull/4984) and [#4934](https://github.com/NOAA-EMC/global-workflow/pull/4934), providing comments for improvements.

---

## Week of 6/1/2026-6/5/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) | global-workflow | [dev/gfs.v17] Forecast Manager: Real-Time Product Copy to COM with Adaptive, Component-Aware Segment Management | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/gfsv1-gdas-forecast-mgr branch) | Update script paths to use global variables for consistency · Refactor variable names in split_table_by_sentinel function for clarity · Update script paths to use USHglobal for consistency |
| global-workflow (feature/gfsv17-ecflow branch) | blueprint · feat(c96): refactor build_def.py for improved trigger and ensemble handl… · feat(c96): downscale PBS resources for development testing |
| global-workflow (feature/gfsv17-forecast_manager branch) | Refactor variable names in split_table_by_sentinel function for clarity · Update script paths to use USHglobal for consistency · chore(ecf): Add event ID to release_gfs_fcst_manager events |
| global-workflow (feature/gfsv17-modules branch) | Enhance module loading for GDAS and GFS scripts · Update module loading for GDAS and GFS analysis and forecast scripts |

### 💾 Work Summary
Worked on the open pull request [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) in global-workflow, which introduced a forecast manager for real-time product copying to COM. Continued in-progress work on the branch global-workflow/feature/gfsv1-gdas-forecast-mgr by updating script paths to use global variables and refactoring variable names for clarity. In the branch global-workflow/feature/gfsv17-ecflow, focused on refactoring build_def.py for improved trigger and ensemble handling. Enhanced module loading for GDAS and GFS scripts in the branch global-workflow/feature/gfsv17-modules. Overall efforts aimed at improving consistency, clarity, and functionality across various components of the global workflow.

---

## Week of 5/25/2026-5/29/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) | global-workflow | [dev/gfs.v17] Forecast Manager: Real-Time Product Copy to COM with Adaptive, Component-Aware Segment Management | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/gfsv1-gdas-forecast-mgr branch) | fix(CICE_postdet): create empty ice product table for non-manager runs · fix: gdas ocean/ice COM log sentinels for Rocoto datadep · fix: gdas ocean/ice products use wrong YAML and wrong ICE filename |
| global-workflow (feature/gfsv17-forecast_manager branch) | fix(forecast_predet): adjust FV3 output frequency calculation to include… · Revert "fix(forecast_manager): replace cpfs with cp and add retry logic … · fix(forecast_postdet): update handling of fcst_table_ready_seg to suppor… |
| global-workflow (feature/gfsv17-gdas-manager branch) | fix(forecast_predet): adjust FV3 output frequency calculation to include… · Revert "fix(forecast_manager): replace cpfs with cp and add retry logic … |

### 💾 Work Summary
Worked on the open pull request [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) in global-workflow, which introduced a forecast manager for real-time product copying to COM with adaptive segment management. Fixed several issues related to forecast output frequency calculations and independent forecast manager restarts. Updated the fcst_manager script and command to utilize the HOMEglobal path for improved clarity. In-progress work included adjustments in branches global-workflow/feature/gfsv1-gdas-forecast-mgr and global-workflow/feature/gfsv17-forecast_manager, focusing on creating empty product tables and refining log sentinels for ocean and ice products. Continued to implement feedback and enhancements based on team suggestions throughout the week.

---

## Week of 5/18/2026-5/22/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4895](https://github.com/NOAA-EMC/global-workflow/pull/4895) | global-workflow | [dev/gfs.v17] Add informative error messages to all err_exit calls | 🟣 Merged |
| [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) | global-workflow | [dev/gfs.v17] Forecast Manager: Real-Time Product Copy to COM with Adaptive, Component-Aware Segment Management | ⬜ Draft |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/gfsv1-gdas-forecast-mgr branch) | Refactor CICE post-processing to streamline file registration and loggin… · Enhance CICE output handling by adding initial condition snapshot manage… · Update CICE post-processing to manage initial condition snapshots for ma… |
| global-workflow (feature/gfsv17-fatal_error branch) | Update ush/tropcy_relocate.sh · Update dev/jobs/JGLOBAL_ENKF_ARCHIVE_VRFY |
| global-workflow (feature/gfsv17-forecast_manager branch) | Refactor CICE post-processing to streamline file registration and loggin… · Enhance CICE output handling by adding initial condition snapshot manage… · Update CICE post-processing to manage initial condition snapshots for ma… |

### 💾 Work Summary
Merged [#4895](https://github.com/NOAA-EMC/global-workflow/pull/4895), which added informative error messages to all err_exit calls in global-workflow, addressing an identified issue for GCAFS. Continued work on [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) to enhance the forecast manager for real-time product copying and adaptive segment management. In-progress tasks included refactoring CICE post-processing to streamline file registration and logging, enhancing CICE output handling with initial condition snapshot management, and updating configuration scripts for improved resource management in the global-workflow repository. Additional focus was placed on improving sentinel logging for ocean and ice models and refining size reference logic for missing logs.

---

## Week of 5/11/2026-5/15/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4895](https://github.com/NOAA-EMC/global-workflow/pull/4895) | global-workflow | [dev/gfs.v17] Add informative error messages to all err_exit calls | 🟢 Open |
| [#4860](https://github.com/NOAA-EMC/global-workflow/pull/4860) | global-workflow | [develop] Forecast Manager: Real-Time Product Copy to COM with Adaptive, Component-Aware Segment Management | ⬜ Draft |
| [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) | global-workflow | [dev/gfs.v17] Forecast Manager: Real-Time Product Copy to COM with Adaptive, Component-Aware Segment Management | ⬜ Draft |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/develop-forecast_manager branch) | Set default segment index to 0 in exglobal_forecast.sh and update echo s… · Remove duplicate source_file assignment |
| global-workflow (feature/gfsv17-fatal_error branch) | Refine error messages for aerosol, atmospheric, marine, and snow analysi… · Remove obsolete scripts for wave current and ice preprocessing; add new … |
| global-workflow (feature/gfsv17-forecast_manager branch) | Update gfs_tasks.py: modify product history file templates and dependenc… · Update gfs_tasks.py: change dependency condition for ocean component fro… · Update exglobal_cleanup.sh and gfs_tasks.py: enhance cleanup process for… |
| global-workflow (feature-gfsv17-UPP_update branch) | Update output directory handling for atmospheric analysis in UPP workflo… |

### 💾 Work Summary
Worked on enhancing error handling in global-workflow by adding informative messages to all err_exit calls, addressing issues flagged for GCAFS. Continued development of the forecast manager, focusing on real-time product copying to COM with adaptive segment management. In-progress work in the global-workflow repository included setting default segment indices and refining error messages for various analysis scripts. Updated gfs_tasks.py to modify product history file templates and dependency conditions for ocean and ice components, while enhancing cleanup processes for logs. Reviewed PRs [#4907](https://github.com/NOAA-EMC/global-workflow/pull/4907) and [#2](https://github.com/AntonMFernando-NOAA/global-workflow/pull/2), providing feedback to improve overall functionality and clarity.

---

## Week of 5/4/2026-5/8/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4895](https://github.com/NOAA-EMC/global-workflow/pull/4895) | global-workflow | [dev/gfs.v17] Add informative error messages to all err_exit calls | 🟢 Open |
| [#4860](https://github.com/NOAA-EMC/global-workflow/pull/4860) | global-workflow | (develop) Forecast Manager: Real-Time Product Copy to COM with Adaptive, Component-Aware Segment Management | ⬜ Draft |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/develop-forecast_manager branch) | Apply suggestion from @DavidHuber-NOAA · Refactor fcst_manager.sh and JGLOBAL_FORECAST_MANAGER for improved modul… · Refactor resource allocation in fcst_manager and update application conf… |
| global-workflow (feature/gfsv17-fatal_error branch) | Refactor error handling in tropcy_relocate.sh to use direct exit calls a… · Enhance error handling in job scripts by adding descriptive messages to … · Enhance error handling by adding descriptive messages to err_exit calls … |
| global-workflow (feature/gfsv17-forecast_manager branch) | Rename forecast_mgr.sh to forecast_manager.sh and update related referen… · Rename forecast_mgr to forecast_manager across scripts and configuration… · Forecast manager: rename mgr->manager, simplify init timeout |
| global-workflow (feature/homeglobal_17 branch) | update ufs_utils HOMEglobal · Update build_compute.sh to use HOMEglobal instead of HOMEgfs · add ufs_utils changes |
| EMC_verif-global (feature/gfsv17-HOMEglobal branch) | Update FIXverif_global path to use FIXglobal directory |
| GDASApp (feature/gfsv17-HOMEglobal branch) | Update ioda submodule to 724af19e · Update jcb-gdas to deb8fb2 (Marine QC updates for GFSv17 #233) to includ… |
| UFS_UTILS (feature/gfsv17-HOMEglobal branch) | Refactor scripts to use HOMEglobal variable for consistency across globa… · Fix export statements for FIXgfs variable across multiple scripts |

### 💾 Work Summary
Enhanced error handling in multiple job scripts within the global-workflow repository by adding descriptive messages to all err_exit calls, addressing issues flagged for GCAFS. Worked on improving the forecast manager in global-workflow, focusing on real-time product copying to COM with adaptive segment management. In-progress tasks included refactoring fcst_manager.sh and JGLOBAL_FORECAST_MANAGER for better module loading and clarity in the global-workflow/feature/develop-forecast_manager branch, as well as updating paths and variables for consistency across scripts in the EMC_verif-global and UFS_UTILS repositories. Reviewed PR [#4860](https://github.com/NOAA-EMC/global-workflow/pull/4860) and provided comments to assist in the development process.

---

## Week of 4/27/2026-5/1/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4831](https://github.com/NOAA-EMC/global-workflow/pull/4831) | global-workflow | [gfs.v17] Eliminate Wave Postprocessing Warnings and Suppress Creation of Empty Output Directories | 🟣 Merged |
| [#4860](https://github.com/NOAA-EMC/global-workflow/pull/4860) | global-workflow | (develop) Forecast Manager: Real-Time Product Copy to COM with Adaptive, Component-Aware Segment Management | ⬜ Draft |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (feature/develop-forecast_manager branch) | Add exglobal_forecast_manager.sh script for MPMD component management · Refactor FV3 output handling in forecast_postdet.sh for improved clarity… · Refactor WW3 and MOM6 output handling in forecast_postdet.sh for improve… |
| global-workflow (feature/gfsv17-forecast_manager branch) | blueprint · Refactor config.resources script for improved clarity and maintainabilit… · Change file permissions to executable for fcst_mgr.sh, JGLOBAL_FORECAST_… |

### 💾 Work Summary
Merged [#4831](https://github.com/NOAA-EMC/global-workflow/pull/4831), which eliminated wave postprocessing warnings and suppressed the creation of empty output directories. Continued work in the global-workflow repository on the branch global-workflow/feature/develop-forecast_manager, adding the exglobal_forecast_manager.sh script for MPMD component management and refactoring FV3, WW3, and MOM6 output handling in forecast_postdet.sh for improved clarity and efficiency. In the branch global-workflow/feature/gfsv17-forecast_manager, refactored the config.resources script for better maintainability and changed file permissions for fcst_mgr.sh, JGLOBAL_FORECAST_MGR, and gfs_tasks.py. Reviewed [#4860](https://github.com/NOAA-EMC/global-workflow/pull/4860) with comments provided.

---

## Week of 4/20/2026-4/24/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4782](https://github.com/NOAA-EMC/global-workflow/pull/4782) | global-workflow | [develop] Enforces complex2 packing for AWIPS GRIB2 and improves unbound variable handling | 🟣 Merged |
| [#4831](https://github.com/NOAA-EMC/global-workflow/pull/4831) | global-workflow | [gfs.v17] Eliminate Wave Postprocessing Warnings and Suppress Creation of Empty Output Directories | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bug/develop-coupled_restart branch) | Refactor UFS_det function to improve restart file checks · comment change · Enhance UFS_det function to clarify filename processing for restart file… |
| global-workflow (feature/develop-forecast_manager branch) | blueprint · Refactor config.resources script for improved clarity and maintainabilit… · Change file permissions to executable for fcst_mgr.sh, JGLOBAL_FORECAST_… |
| global-workflow (feature/gfsv17-feature-empty_com branch) | Remove creation of COMOUT_ICE_RESTART · Refactor directory creation conditions for clarity in exglobal_enkf_sfc_… · Update dev/scripts/exglobal_enkf_sfc_gcycle.sh |
| global-workflow (test_restart branch) | Fix MOM6 output file naming convention in UFS_det function |

### 💾 Work Summary
Merged [#4782](https://github.com/NOAA-EMC/global-workflow/pull/4782), which enforced complex2 packing for AWIPS GRIB2 and improved unbound variable handling. Addressed warnings in wave postprocessing in the open PR [#4831](https://github.com/NOAA-EMC/global-workflow/pull/4831). Refactored directory creation conditions for clarity in `exglobal_enkf_sfc_gcycle.sh` and `forecast_postdet.sh`, while also ensuring conditional directory creation for `COMOUT_ATMOS_RESTART`. In-progress work in the global-workflow repository included refactoring the UFS_det function to enhance restart file checks and filename processing, as well as improving the clarity and maintainability of the `config.resources` script. Continued work on removing the creation of `COMOUT_ICE_RESTART` and fixing the MOM6 output file naming convention in the UFS_det function.

---

## Week of 4/13/2026-4/17/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4771](https://github.com/NOAA-EMC/global-workflow/pull/4771) | global-workflow | [dev/gfs.v17] Add Less-Strict Error Handling | 🟣 Merged |
| [#4752](https://github.com/NOAA-EMC/global-workflow/pull/4752) | global-workflow | [develop] Eliminate Wave Postprocessing Warnings and Suppress Creation of Empty Output Directories | 🟣 Merged |
| [#4782](https://github.com/NOAA-EMC/global-workflow/pull/4782) | global-workflow | [develop] Enforces complex2 packing for AWIPS GRIB2 and improves unbound variable handling | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bug/develop-coupled_restart branch) | Fix MOM6 output file naming convention in UFS_det function |
| global-workflow (feature/COM_compare branch) | Add diff_ROTDIR.py for comparing experiment ROTDIR cycle directories |
| global-workflow (feature/develop-compath branch) | Implement COM path resolution script for WCOSS2 and development environm… |
| global-workflow (feature/gfsv17-feature-empty_com branch) | Refactor output directory creation in various scripts · [dev/gfs.v17] Add Less-Strict Error Handling (#4771) |
| global-workflow (feature/wgrib_j2ignore_merge branch) | gfs->global typo · Update WGRIB2 parameter paths to use global configuration · Remove unused set_trace command from exgfs_awips_20km_1p0deg.sh |

### 💾 Work Summary
Merged pull requests [#4771](https://github.com/NOAA-EMC/global-workflow/pull/4771) and [#4752](https://github.com/NOAA-EMC/global-workflow/pull/4752) in global-workflow, enhancing error handling and eliminating wave postprocessing warnings. Opened pull request [#4782](https://github.com/NOAA-EMC/global-workflow/pull/4782) to enforce complex2 packing for AWIPS GRIB2 and improve unbound variable handling. In-progress work included fixing the MOM6 output file naming convention in the global-workflow/bug/develop-coupled_restart branch, adding diff_ROTDIR.py for comparing experiment ROTDIR cycle directories in the global-workflow/feature/COM_compare branch, and implementing a COM path resolution script for WCOSS2 in the global-workflow/feature/develop-compath branch. Additionally, refactored output directory creation in various scripts within the global-workflow/feature/gfsv17-feature-empty_com branch.

---

## Week of 4/6/2026-4/10/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4754](https://github.com/NOAA-EMC/global-workflow/pull/4754) | global-workflow | Enhance `timer.sh` for Direct Invocation | 🟣 Merged |
| [#4664](https://github.com/NOAA-EMC/global-workflow/pull/4664) | global-workflow | Eliminate CI Platform Reliance, Prioritize Hosts Config, Add Less-Strict Error Handling, and Link Only Required CCPP Suite XMLs | 🟣 Merged |
| [#4658](https://github.com/NOAA-EMC/global-workflow/pull/4658) | global-workflow | [develop] Add GFS Low-Resolution Test Case | 🟣 Merged |
| [#4771](https://github.com/NOAA-EMC/global-workflow/pull/4771) | global-workflow | [dev/gfs.v17] Add Less-Strict Error Handling | 🟢 Open |
| [#4752](https://github.com/NOAA-EMC/global-workflow/pull/4752) | global-workflow | [develop] Eliminate Wave Postprocessing Warnings and Suppress Creation of Empty Output Directories | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bug/warning_wave branch) | Update ush/forecast_predet.sh · Update dev/scripts/exglobal_atmos_sfcanl.sh · Update dev/jobs/JGLOBAL_ATMOS_SFCANL |
| global-workflow (feature/set_less_strict branch) | Enhance error handling in set_strict function to include pipeline failur… |
| global-workflow (feature/timer_source branch) | Add argument validation for direct script invocation in timer.sh · Remove timer.sh sourcing from jjob_shell_setup.sh and update timer.sh pe… · Refactor _set_yaml_list_from_arg to initialize _yaml_list as an empty ar… |
| global-workflow (feature/wgrib_j2ignore_merge branch) | Add support for Jinja2 template files in bash code analysis and set WGRI… |

### 💾 Work Summary
Merged several pull requests in the global-workflow repository, including enhancements to `timer.sh` for direct invocation, elimination of CI platform reliance, and the addition of a GFS low-resolution test case. Updated error handling mechanisms and improved compatibility in grib2 file generation. In-progress work in the global-workflow repository focused on updating scripts and job configurations to address warnings in wave postprocessing, enhancing error handling in the `set_strict` function, and refining argument validation in `timer.sh`. Reviewed and commented on PR [#4752](https://github.com/NOAA-EMC/global-workflow/pull/4752), contributing to ongoing improvements in the project.

---

## Week of 3/30/2026-4/3/2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
_No pull requests this week._

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bug/generate_wf_hostfiles branch) | Enhance documentation in set_strict.sh to clarify strict mode behavior · Link specific CCPP suite XML files in link_workflow.sh |
| global-workflow (bug/warning_wave branch) | update wxflow · wxflow add copy function · Remove unnecessary directory creation for wave station outputs and strea… |
| global-workflow (feature/lowres_CI branch) | Add 'hera' to the list of workflows |
| GDASApp (bug/bump branch) | Remove redundant directory creation for bump in ocean analysis output |
| wxflow (feature/dir_to_files branch) | Add prepare_copy function to validate source and create target directory · Rename prepare_copy function to create_dir_before_copy for clarity · Enhance create_dir_before_copy to create target directory and copy sourc… |

### 💾 Work Summary
- Enhanced documentation in `set_strict.sh` to clarify strict mode behavior and linked specific CCPP suite XML files in `link_workflow.sh` in branch `global-workflow/bug/generate_wf_hostfiles`.
- Updated `wxflow` to add a copy function, removed unnecessary directory creation for wave station outputs, and streamlined file handling in analysis stats in branch `global-workflow/bug/warning_wave`.
- Added 'hera' to the list of workflows in branch `global-workflow/feature/lowres_CI`.
- Removed redundant directory creation for bump in ocean analysis output in branch `GDASApp/bug/bump`.
- Added `prepare_copy` function to validate source and create target directory, renamed it to `create_dir_before_copy` for clarity, and enhanced it to create the target directory and copy the source file or directory in branch `wxflow/feature/dir_to_files`.

---

## Week of March 23–27, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4664](https://github.com/NOAA-EMC/global-workflow/pull/4664) | global-workflow | Eliminate Reliance on CI Platform Settings in `generate_workflows.sh` and Prioritize Hosts Configuration | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (bug/generate_wf_hostfiles branch) | remove numbering · update -I option · update dev/workflow/hosts.py |
| global-workflow (bug/warning_wave branch) | update wave_sbs · create restart dirs only when copying · add NET specific logic |
| global-workflow (feature/less-strict branch) | Enhance documentation in set_strict.sh to clarify strict mode behavior |

### 💾 Work Summary
Worked on the open pull request [#4664](https://github.com/NOAA-EMC/global-workflow/pull/4664) in global-workflow, focusing on eliminating reliance on CI platform settings in `generate_workflows.sh` and prioritizing hosts configuration. Commits included removing numbering, updating the -I option, and modifying `dev/workflow/hosts.py`. In-progress work in the branch global-workflow/bug/generate_wf_hostfiles involved similar updates, while the branch global-workflow/bug/warning_wave addressed enhancements to `wave_sbs`, created restart directories only when copying, and added NET-specific logic. Additionally, work in global-workflow/feature/less-strict aimed to enhance documentation in `set_strict.sh` to clarify strict mode behavior.

---

## Week of March 16–20, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4662](https://github.com/NOAA-EMC/global-workflow/pull/4662) | global-workflow | HOTFIX: Remove Preamble Sourcing in `gempak` Scripts | 🟣 Merged |
| [#4661](https://github.com/NOAA-EMC/global-workflow/pull/4661) | global-workflow | Convert NET/global conversion scripts from Bash to Python | 🟣 Merged |
| [#4664](https://github.com/NOAA-EMC/global-workflow/pull/4664) | global-workflow | Eliminate Reliance on CI Platform Settings in `generate_workflows.sh` and Prioritize Hosts Configuration | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Description |
|--------|------------------|
| `global-workflow/bug/generate_wf_hostfiles` | Revert "update generate_workflow" · remove icsdir_root · changed ICSDIR_ROOT in yamls |
| `global-workflow/hotfix/gempak` | update gempak jobs · update file copy requirement · add else and warning |

### 💾 Work Summary
This week, I merged two important pull requests in the global-workflow repository: [#4662](https://github.com/NOAA-EMC/global-workflow/pull/4662) addressed a hotfix to remove preamble sourcing in `gempak` scripts, while [#4661](https://github.com/NOAA-EMC/global-workflow/pull/4661) converted NET/global conversion scripts from Bash to Python. I also opened a new pull request, [#4664](https://github.com/NOAA-EMC/global-workflow/pull/4664), focusing on eliminating reliance on CI platform settings in `generate_workflows.sh`. In addition, I worked on the branch global-workflow/bug/generate_wf_hostfiles, where I reverted an update to `generate_workflow`, removed `icsdir_root`, and changed `ICSDIR_ROOT` in YAML files. I opened issue [#2092](https://github.com/NOAA-EMC/GDASApp/issues/2092) in GDASApp to remove preamble sourcing in GDAS scripts and reviewed PR [#4664](https://github.com/NOAA-EMC/global-workflow/pull/4664).

---

## Week of March 9–13, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4638](https://github.com/NOAA-EMC/global-workflow/pull/4638) | global-workflow | Standard Variables Separation and Dedicated Scripts for Bash_Utils and Preamble Functions | 🟣 Merged |
| [#4634](https://github.com/NOAA-EMC/global-workflow/pull/4634) | global-workflow | HOTFIX: Update `verif_global` Submodule to Fix GFS-to-Global Variable Conversion Bug | 🟣 Merged |
| [#223](https://github.com/NOAA-EMC/EMC_verif-global/pull/223) | EMC_verif-global | HOTFIX: Replace All GFS Variables with Global Variables | 🟣 Merged |
| [#4658](https://github.com/NOAA-EMC/global-workflow/pull/4658) | global-workflow | Add GFS Low-Resolution Test Case | ⬜ Draft |

### 🌿 Branch Work
| Branch | Work Description |
|--------|------------------|
| `global-workflow/bug/generate_wf_hostfiles` | update generate_workflow |
| `global-workflow/feature/gfsv17_lowres_test` | update yaml · update script to add ARCH_WARMICFREQ · update all the arch_tars configs for consistencey |
| `global-workflow/feature/lowres_CI` | add CI test files · add separate arch_tars config files · fixed shellcheck error |
| `global-workflow/feature/stnd_vars_jjob` | update strict functions · update data wipe function · update data function |
| `global-workflow/fixture/convert_scripts_py` | update python scripts · update converters · update scripts example |

### 💾 Work Summary
This week, I focused on enhancing the global workflow by merging several important pull requests, including [#4638](https://github.com/NOAA-EMC/global-workflow/pull/4638), which introduced standard variable separation and dedicated scripts for Bash utilities and preamble functions. I also addressed a critical bug related to GFS-to-global variable conversion with [#4634](https://github.com/NOAA-EMC/global-workflow/pull/4634), ensuring that the `verif_global` submodule was updated correctly. Additionally, I made a hotfix in [#223](https://github.com/NOAA-EMC/EMC_verif-global/pull/223) to replace all instances of `gfs` variables with `global` variables, correcting an oversight from a previous update. Beyond the pull requests, I worked on the global-workflow/bug/generate_wf_hostfiles branch to update the workflow generation process and made significant progress on the global-workflow/feature/gfsv17_lowres_test branch by updating YAML configurations and scripts for consistency. I also added CI test files and addressed shellcheck errors in the global-workflow/feature/lowres_CI branch, further improving our code quality and testing framework.

---

## Week of March 2–6, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4591](https://github.com/NOAA-EMC/global-workflow/pull/4591) | global-workflow | Update g-w gfsv17 Branch to the Latest UFS_UTILS Submodule Update in gfsv17 Branch | 🟣 Merged |
| [#2073](https://github.com/NOAA-EMC/GDASApp/pull/2073) | GDASApp | Update EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) | 🟣 Merged |
| [#1132](https://github.com/ufs-community/UFS_UTILS/pull/1132) | UFS_UTILS | Update EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) | 🟣 Merged |
| [#4540](https://github.com/NOAA-EMC/global-workflow/pull/4540) | global-workflow | Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global (VARglobal) Naming | 🟣 Merged |

### 🌿 Branch Work
| Branch | Work Description |
|--------|------------------|
| `global-workflow/feature/gfsv17_lowres_test` | Update g-w gfsv17 Branch to the Latest UFS_UTILS Submodule Update in gfs… |
| `global-workflow/feature/stnd_vars_jjob` | Move NCO standard vars from config.base.j2 to jjob_standard_vars.sh · update JJOBS · seperate shell setup and variables |
| `EMC_verif-global/maint/rename_hotfix` | update FIXglobal |

### 💾 Work Summary
This week, I focused on updating the EE2 environment variables across multiple repositories to align with the global workflow naming convention. I merged several pull requests, including [#2073](https://github.com/NOAA-EMC/GDASApp/pull/2073) and [#1132](https://github.com/ufs-community/UFS_UTILS/pull/1132), which involved replacing NET-specific variables like VARgfs with the more universal VARglobal in both GDASApp and UFS_UTILS. Additionally, I worked on the branch global-workflow/feature/gfsv17_lowres_test to ensure the global-workflow repository was updated with the latest UFS_UTILS submodule changes. I also made adjustments in the branch global-workflow/feature/stnd_vars_jjob by moving NCO standard variables to a new script and separating the shell setup from the variable definitions. Finally, I updated FIXglobal in the branch EMC_verif-global/maint/rename_hotfix to enhance our verification processes.

---

## Week of February 23–27, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#1133](https://github.com/ufs-community/UFS_UTILS/pull/1133) | UFS_UTILS | Update UFS_UTILS gfsv17 Branch to Ensure Compatibility with the g-w gfsv17 Branch | 🟣 Merged |
| [#216](https://github.com/NOAA-EMC/EMC_verif-global/pull/216) | EMC_verif-global | Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global Naming | 🟣 Merged |
| [#202](https://github.com/NOAA-EMC/GSI-Monitor/pull/202) | GSI-Monitor | Rename EE2 Environment Variables: Replace NET-Specific (VARgfs) with Global Naming | 🟣 Merged |

### 🌿 Branch Work
| Branch | Work Description |
|--------|------------------|
| `GDASApp/main/EE2_global` | update HOMEgfs->HOMEglobal |
| `GSI-Monitor/maint/EE2_rename_global` | remove vars |
| `UFS_UTILS/EE2_gfs17` | update sorc/global_cycle.fd/cycle.F90 · typo |
| `UFS_UTILS/maint/gfs17_EE2_global` | Reapply "point to production/GFS.v17 in ccpp-physics" |
| `UFS_UTILS/maint/update_hash` | update sorc/global_cycle.fd/cycle.F90 · typo |

### 💾 Work Summary
This week, I focused on enhancing compatibility across several projects. I merged [#1133](https://github.com/ufs-community/UFS_UTILS/pull/1133) in UFS_UTILS to ensure the gfsv17 branch aligns with the g-w gfsv17 branch. Additionally, I completed [#216](https://github.com/NOAA-EMC/EMC_verif-global/pull/216) and [#202](https://github.com/NOAA-EMC/GSI-Monitor/pull/202), both of which involved renaming EE2 environment variables to adopt a global naming convention, ensuring compatibility with the global workflow in EMC_verif-global and GSI-Monitor respectively. I also made progress on branch work in GDASApp by updating HOMEgfs to HOMEglobal, and in GSI-Monitor, I am refining variable names. In UFS_UTILS, I am addressing typos and reapplying necessary changes to maintain consistency across branches.

---

## Week of February 16–20, 2026
_Automatically maintained log of weekly activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4577](https://github.com/NOAA-EMC/global-workflow/pull/4577) | global-workflow | Add daily wiki update automation (weekdays, 06:00 UTC) | 🟢 Open |

### 💻 Commits
_No commits._

### 💾 Work Summary
During the week of February 16–20, 2026, the developer opened a pull request in **global-workflow** to add daily wiki update automation (weekdays, 06:00 UTC) ([#4577](https://github.com/NOAA-EMC/global-workflow/pull/4577)).

---
