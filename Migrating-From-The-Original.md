This very simple guide should be of use if you're migrating from the OG `project.nvim`.

## Relevant Changes

- Due to [Discussion #5](https://github.com/DrKJeff16/project.nvim/discussions/5) I have decided to rename the module from `project_nvim` to `project`
- I renamed `lua/project_nvim/project.lua` to `lua/project/api.lua` to avoid confusion and to extend that file like an API

## What To Do

The process should be simple, really. In your setup, just modify your `require('project_nvim')` statements accordingly.

Let's say you use `lazy.nvim`:

```lua
--- ORIGINAL PLUGIN
{
  'ahkmedhalf/project.nvim',
  -- ...
  config = function()
    require('project_nvim').setup(...)
  end,
}
```

You have easier migration alternatives:

<details>
<summary><ins>Keep using</ins> <code>config</code></summary>

```lua
{
  'DrKJeff16/project.nvim',
  -- ...
  config = function()
    require('project').setup(...)
  end,
}
```

</details>

<details>
<summary><b><ins>RECOMMENDED</b>: Use</ins> <code>opts</code> <ins>instead</ins></summary>

```lua
{
  'DrKJeff16/project.nvim',
  -- ...
  opts = {
    -- ...
  },
}
```

</details>

<div align="center">

[**<== Previous Entry**](https://github.com/DrKJeff16/project.nvim/wiki/Keymaps) | [**Index**](https://github.com/DrKJeff16/project.nvim/wiki) | [**Next Entry ==>**](https://github.com/DrKJeff16/project.nvim/wiki/Tips-And-Tricks)

</div>