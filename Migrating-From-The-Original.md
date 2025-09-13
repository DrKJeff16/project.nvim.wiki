# Migrating From The Original

This very simple guide should be of use if you're migrating from the OG `project.nvim`.

## Relevant Changes

- Due to Discussion #5 I have decided to rename the module from `project_nvim` to `project`
- I renamed `lua/project_nvim/project.lua` to `lua/project/api.lua` to avoid confusion and to extend that file like an API