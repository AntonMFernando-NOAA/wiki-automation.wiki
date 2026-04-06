# Progress Report

- **April 2026**:
  - Merged changes in global-workflow to eliminate CI platform reliance, prioritize hosts configuration, add less-strict error handling, and link only required CCPP suite XMLs.  
  - Enhanced documentation in global-workflow for set_strict.sh to clarify strict mode behavior and linked specific CCPP suite XML files in link_workflow.sh.  
  - Updated GOCART output command in global-workflow and ensured the output directory exists, while moving varbc_params.tar to the optional section in gdas_restarta.yaml.j2.  
  - Modified gdas_restarta.yaml.j2 in global-workflow to include varbc_params.tar in the required section, ensuring the tarball is always copied to COM in jedi.py.  
  - Added 'hera' to the list of workflows in global-workflow and implemented argument validation for direct script invocation in timer.sh, while removing sourcing from jjob_shell_setup.sh and updating timer.sh permissions.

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
