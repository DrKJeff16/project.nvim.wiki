- (2025/09/21): Due to issue [#18](https://github.com/DrKJeff16/project.nvim/issues/18), `fzf-lua` integration is now enabled in `setup()`. See `:h Project.Config.FzfLua` for more info.
- (2025/09/22): The `setup()` option for enabling logging has been reworked:
  ```lua
  -- BEFORE
  require('project').setup({
    logging = true,
  })

  -- AFTER
  require('project').setup({
    log = {
      enabled = true,
    },
  })
  ```

---

<div align="center">

~**<== Previous Entry**~ | [**Index**](https://github.com/DrKJeff16/project.nvim/wiki) | [**Next Entry ==>**](https://github.com/DrKJeff16/project.nvim/wiki/Keymaps)

</div>