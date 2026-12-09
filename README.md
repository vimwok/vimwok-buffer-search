# Buffer search for Neovim

Literal search and replacement in the active file buffer. The package requires `nvim-editor-core` on the runtime path and supports Neovim 0.10 or newer.

Run `require("nvim_buffer_search").setup()` to register `:FindInBuffer` and `:ReplaceInBuffer`. The action descriptors in `nvim_buffer_search.actions` recommend `<leader>fs` and `<leader>fc`. A profile can use them to register keys and build its reference.

<!-- package-keys -->
## Developer profile shortcuts

`<leader>` is Space.

| Key | Mode | Action |
| --- | --- | --- |
| `<leader>fs` | n | Find text in current file |
| `<leader>fc` | n | Replace text in current file |

#### Current-file search / replace (Space fs / fc)

| Key | Mode | Action |
| --- | --- | --- |
| `<C-n> / <C-p>` | n/i | Preview next / previous match, wrapping through the list |
| `<CR>` | i | Find dialog: jump and close; Replace dialog: move to Replace / replace one |
| `<CR>` | n | Result list: jump to the match and close |
| `<C-r>` | n/i | Replace the current match and advance |
| `<C-a>` | n/i | Replace all matches in the current buffer |
| `<Tab> / <S-Tab>` | n/i | Next / previous field or result list |
| `<C-u>` | i | Clear the active input field |
| `j / k` | n | Result list: next / previous match |
| `<Esc> / <C-c>` | n/i | Close the dialog; completed replacements stay undoable |
| `q` | n | Close from the result list |
<!-- /package-keys -->
