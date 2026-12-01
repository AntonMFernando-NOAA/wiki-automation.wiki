# Progress Report

- **November 2026**:
  - Merged updates to the `gfs-utils` submodule in [global-workflow PR #5410](https://github.com/NOAA-EMC/global-workflow/pull/5410) to support NIMBUS integration.
  - Implemented changes in [global-workflow PR #5379](https://github.com/NOAA-EMC/global-workflow/pull/5379) to relocate enkfgdas forecast triggers to individual member tasks, enhancing task management.
  - Added an ecFlow suite generator for GFS forecast-only workflows in [global-workflow PR #5302](https://github.com/NOAA-EMC/global-workflow/pull/5302), aligning with the existing Rocoto architecture.
  - Removed obsolete files related to the rdbfmsua project in the gfs.v17 branch of gfs-utils, streamlining the codebase and eliminating outdated references.
  - Developed new scripts for atmospheric and oceanic workflows in the develop branch of global-workflow, including management and processing tools for forecasts and marine observations.

- **October 2026**:
  - Updated the 'wavepostpnt' task type from 'verf' to 'product' across multiple branches in global-workflow, enhancing task clarity and functionality.
  - Refactored ECFlow scripts in the develop branch of global-workflow by removing legacy scripts and implementing new versions for better organization and clarity.
  - Enabled arch_tars on Ursa in the C48_ATM_ecflow test, contributing to improved testing capabilities in the develop branch of global-workflow.
  - Conditioned task names to include 'earc_tars' in the gfs.v17 branch of global-workflow, ensuring more accurate task identification during execution.
  - Worked on various enhancements and fixes in the develop branch of global-workflow, focusing on improving overall workflow efficiency and task management.

- **September 2026**:
  - Merged several pull requests in the develop branch of global-workflow, including updates for consistent naming of ecFlow scripts and enhancements to GSI diagnostic staging, as seen in [PR #5275](https://github.com/NOAA-EMC/global-workflow/pull/5275) and [PR #5266](https://github.com/NOAA-EMC/global-workflow/pull/5266).
  - Removed unnecessary hurricane relocation logic from the tropical cyclone QC job in the develop branch of global-workflow, as documented in [PR #5264](https://github.com/NOAA-EMC/global-workflow/pull/5264).
  - Implemented improvements to JTWC bulletin handling and added a fake DBN alert stub for testing purposes, which can be found in [PR #5260](https://github.com/NOAA-EMC/global-workflow/pull/5260).
  - Initiated multiple in-progress branches, including global-workflow/bugfix/gaeac6-dtn for converting job script filenames to lowercase and adding module types, as well as global-workflow/feature/CDATE_and_JTWC to standardize date variable naming across workflows.
  - Opened two issues in global-workflow, addressing the need for a C48 ATM forecast-only test on Ursa and the development of an ecFlow suite generator, referenced in [issue #5301](https://github.com/NOAA-EMC/global-workflow/issues/5301) and [issue #5300](https://github.com/NOAA-EMC/global-workflow/issues/5300).

- **August 2026**:
  - Merged a pull request in global-workflow to fix the OCN product table's sentinel filename issue, resolving issue [#5209](https://github.com/NOAA-EMC/global-workflow/issues/5209).
  - Addressed the retention of per-product ATM dependency logs in COM to prevent deletion after each forecast hour in global-workflow.
  - Cleaned up the shared GSI diagnostic staging directory utilized by analysis producer jobs in global-workflow.
  - Reviewed a pull request in global-workflow related to updates for wave jobs and forecasts, ensuring alignment with current project standards.
  - Continued work on several branches in the gfs.v17 branch of global-workflow, focusing on enhancements to error handling, logging, and the removal of outdated processes.

- **July 2026**:
  - Merged [global-workflow PR #5153](https://github.com/NOAA-EMC/global-workflow/pull/5153): (dev/gfs.v17) ci: GFS-only CI profile for dev/gfs.v17 (exclude GEFS/GCAFS/SFS).
  - Merged [global-workflow PR #5112](https://github.com/NOAA-EMC/global-workflow/pull/5112): (develop) Rename GDAS/ENKFGDAS ocean output prefix from ocn_da to ocn.
  - Merged [wxflow PR #76](https://github.com/NOAA-EMC/wxflow/pull/76): Add `copy_safe` action to FileHandler.
  - Merged [global-workflow PR #5094](https://github.com/NOAA-EMC/global-workflow/pull/5094): (dev/gfs.v17) Align AWIPS 20km forecast-hour fanout with parm-file frequency.
  - Merged [global-workflow PR #5087](https://github.com/NOAA-EMC/global-workflow/pull/5087): Remove hard-coded paths from `obsprep/obsdb`.
  - Merged [GDASApp PR #2183](https://github.com/NOAA-EMC/GDASApp/pull/2183): Remove `config.com` dependency from GDASApp.
  - Merged [global-workflow PR #5068](https://github.com/NOAA-EMC/global-workflow/pull/5068): (dev/gfs.v17) Remove `config.com` dependency from Global Workflow.

- **June 2026**:
  - Merged updates in [global-workflow PR #5039](https://github.com/NOAA-EMC/global-workflow/pull/5039) to replace CDATE variable with PDY and cyc throughout the codebase, enhancing consistency in date handling.
  - Completed renaming of GDAS/ENKFGDAS ocean output prefix in [global-workflow PR #5016](https://github.com/NOAA-EMC/global-workflow/pull/5016) to align output filenames with current standards.
  - Added forecast manager configurations in [global-workflow PR #4980](https://github.com/NOAA-EMC/global-workflow/pull/4980) to the legacy config directory, ensuring compatibility with existing workflows.
  - Engaged in multiple in-progress tasks in the gfs.v17 branch of GDASApp, focusing on updating COM template variables and removing obsolete subprojects.
  - Reviewed [global-workflow PR #5038](https://github.com/NOAA-EMC/global-workflow/pull/5038) regarding the addition of MOM6 hourly output logs capability, providing feedback for further improvements.

- **May 2026**:
  - Merged [global-workflow PR #4895](https://github.com/NOAA-EMC/global-workflow/pull/4895) to add informative error messages to all err_exit calls, addressing an issue flagged for GCAFS and removing err_exit calls from ush/ sc.
  - Worked on integrating the forecast manager for GCAFS in task definitions and scripts in the develop branch of global-workflow, including adding a fcst_manager step to config.resources.
  - Continued development in the gfs.v17 branch of global-workflow to enhance error handling in job scripts by adding descriptive messages to err_exit calls and refactoring error handling in tropcy_relocate.sh.
  - Updated output directory handling for atmospheric analysis in UPP workflow in the gfs.v17 branch of global-workflow to improve overall workflow efficiency.
  - Refactored scripts in UFS_UTILS to use the HOMEglobal variable for consistency across global cycle and ice blend tests, ensuring compatibility across multiple scripts.

- **April 2026**:
  - Merged [global-workflow PR #4831](https://github.com/NOAA-EMC/global-workflow/pull/4831) to eliminate wave postprocessing warnings and suppress creation of empty output directories.
  - Merged [global-workflow PR #4782](https://github.com/NOAA-EMC/global-workflow/pull/4782) to enforce complex2 packing for AWIPS GRIB2 and improve unbound variable handling.
  - Merged [global-workflow PR #4771](https://github.com/NOAA-EMC/global-workflow/pull/4771) to add less-strict error handling in the gfs.v17 branch of global-workflow.
  - Merged [global-workflow PR #4754](https://github.com/NOAA-EMC/global-workflow/pull/4754) to enhance `timer.sh` for direct invocation.
  - Continued work on the develop branch of global-workflow to fix MOM6 output file naming conventions and refactor UFS_det function in the `global-workflow/bug/develop-coupled_restart` branch.
  - Enhanced documentation in set_strict.sh and linked specific CCPP suite XML files in link_workflow.sh while working on the develop branch of global-workflow in the `global-workflow/bug/generate_wf_hostfiles` branch.

- **March 2026**:
  - Merged multiple pull requests in the EMC_verif-global repository, including hotfixes for variable conversions and updates to environment variables for consistency with global workflows.  
  - Converted NET/global conversion scripts from Bash to Python in the global-workflow repository, enhancing maintainability and performance.  
  - Updated scripts in GDASApp to replace NET-specific environment variables with global equivalents, ensuring adherence to the new naming conventions.  
  - Worked on various branches in global-workflow to address bugs and enhance features, including updates to workflow generation and documentation improvements.  
  - Opened issues in wxflow and GDASApp to address the need for a Python function to create directories conditionally and to remove outdated preamble sourcing in scripts.

- **February 2026**:
  - Merged updates in UFS_UTILS to ensure compatibility with the g-w gfsv17 branch by aligning the ufs_utils submodule with the latest changes.  
  - Updated multiple scripts in EMC_verif-global to replace NET-specific environment variables with global naming conventions, enhancing compatibility with the global workflow.  
  - Modified scripts in GSI-monitor to adopt the EE2 global workflow naming convention, ensuring full compatibility with the global workflow.  
  - Continued work in the GDASApp repository to standardize environment variable naming from HOMEgfs to HOMEglobal across various branches.  
  - Progressed on multiple branches in UFS_UTILS to update references from gfs to global, addressing typos and ensuring consistency across the codebase.

- **January 2026**:
  - Merged a hotfix to address the missing creation of the cron script for the regular crontab in the workflow setup.  
  - Updated the link creation for `upp.fd` in the link_workflow.sh script to ensure it exists before referencing any files.  
  - Implemented an email notification system for Rocoto workflows launched by scrontab, enhancing monitoring capabilities.  
  - Refactored the tar archiving logic to a Python-based implementation, improving maintainability and performance in the workflow.  
  - Worked on the global-workflow branch to remove the `path_exists` function and updated the `parm/stage/analysis.yaml.j2` file for clarity.
