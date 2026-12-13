# Copilot instructions

## Architecture

- `init.lua` bootstraps lazy.nvim if missing, loads `lua/vim-options.lua`, imports plugin specs from `lua/plugins/`, then loads `lua/polish.lua`. Plugin versions are recorded in `lazy-lock.json`.
- Each file in `lua/plugins/` returns a lazy.nvim spec or list of specs. Keep plugin-specific setup and mappings in the relevant spec; use `dependencies`, `event`, `cmd`, or `ft` to express loading requirements. Avante is currently disabled in its spec; Copilot completion is configured separately.
- LSP servers are installed through Mason and configured in `lua/plugins/lsp-config.lua`, with completion capabilities from `cmp-nvim-lsp`. Formatting and diagnostics providers are configured separately in `lua/plugins/none-ls.lua`; LSP formatting runs on every buffer write. Check both files when changing language support.
- Treesitter parsers are configured in `lua/plugins/treesitter.lua`. Filetype overrides in `lua/polish.lua` classify YAML under `tasks/`, `roles/`, and `handlers/` as `yaml.ansible`, and register `templ` and `Jenkinsfile`.
- `nvim-cmp` combines LSP, LuaSnip, Copilot, and buffer completion, with separate command-line and SQL sources. Local VS Code-format snippets are registered in `luasnip/package.json` and loaded from `./luasnip/` relative to Neovim's working directory.
- The leader key is space. Global editor settings live in `lua/vim-options.lua`; feature-specific mappings generally live beside the plugin or LSP configuration.

## Validation

- Check Lua syntax without starting this configuration or installing plugins:
  `nvim --clean --headless -c "lua for _, f in ipairs(vim.fn.glob('lua/**/*.lua', false, true)) do assert(loadfile(f)) end; assert(loadfile('init.lua'))" -c qa`
- Check a single Lua file similarly:
  `nvim --clean --headless -c "lua assert(loadfile('lua/plugins/lsp-config.lua'))" -c qa`
- The none-ls configuration uses `stylua` to format Lua. If installed, check a changed file with `stylua --check path/to/file.lua`.
