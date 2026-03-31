# Progress Report

- **January 2026**:
  - Merged a hotfix in global-workflow to address the missing cron script creation for the regular crontab title.
  - Updated the workflow setup in global-workflow by linking `upp.fd` earlier in the script to ensure its availability before referencing any files.
  - Added an email notification system for scrontab-launched Rocoto workflows in global-workflow to enhance monitoring and alerting capabilities.
  - Replaced links with `cpfs/cpreq` in workflow scripts within global-workflow to improve consistency and functionality.
  - Continued work in wxflow by removing the `path_exists` function and updating the `parm/stage/analysis.yaml.j2` template for better clarity and accuracy.
