# vim-configuration

My vim + tmux setup: NERDTree file explorer, Dracula theme, truecolor, fzf fuzzy search, and tab/window navigation.

## Dependencies

Install these first (all user-space, no `sudo` required):

```bash
# NERDTree (file explorer)
git clone --depth 1 https://github.com/preservim/nerdtree.git ~/.vim/pack/vendor/start/nerdtree
vim -u NONE -es -c "helptags ~/.vim/pack/vendor/start/nerdtree/doc" -c q

# Dracula colorscheme for vim
git clone --depth 1 https://github.com/dracula/vim.git ~/.vim/pack/vendor/start/dracula

# vim-polyglot (extended language syntax highlighting)
git clone --depth 1 https://github.com/sheerun/vim-polyglot.git ~/.vim/pack/vendor/start/vim-polyglot

# fzf (fuzzy finder binary + shell integration)
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install --bin --key-bindings --completion --no-update-rc
echo '[ -f ~/.fzf.bash ] && source ~/.fzf.bash' >> ~/.bashrc   # or ~/.zshrc

# fzf.vim (fzf commands inside vim)
git clone --depth 1 https://github.com/junegunn/fzf.vim.git ~/.vim/pack/vendor/start/fzf.vim

# tmux plugin manager (TPM)
git clone --depth 1 https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

`tmux` itself must be installed via your system package manager (e.g. `sudo apt install tmux`).

Then copy `.vimrc` and `.tmux.conf` below into your home directory. Inside tmux, press `prefix + I` (capital I) to have TPM install the remaining tmux plugins (`vim-tmux-navigator`, `dracula/tmux`).

> Content search across files (`:Rg` in fzf.vim) additionally needs `ripgrep` (`sudo apt install ripgrep`) — not included above since it requires root.

## .vimrc

```vim
" --- Global Settings ---
syntax on
filetype plugin indent on

" --- Truecolor + Colorscheme ---
if has('termguicolors')
    set termguicolors
endif
set background=dark
colorscheme dracula

" --- NERDTree Configuration ---
packadd nerdtree
nnoremap <C-n> :NERDTreeToggle<CR>

" --- Fuzzy Search (fzf) ---
set rtp+=~/.fzf
nnoremap <C-p> :Files<CR>
nnoremap <Leader>b :Buffers<CR>
nnoremap <Leader>l :Lines<CR>
let g:fzf_layout = { 'down': '40%' }

" --- Tab Switching ---
nnoremap <Tab> :tabnext<CR>
nnoremap <S-Tab> :tabprevious<CR>
function! s:OpenTabSameDir()
    let l:dir = exists('b:netrw_curdir') ? b:netrw_curdir : expand('%:p:h')
    execute 'tabedit ' . fnameescape(l:dir)
endfunction
nnoremap <C-t> :call <SID>OpenTabSameDir()<CR>
nnoremap <C-c> :call <SID>OpenTabSameDir()<CR>
nnoremap <Leader>1 1gt
nnoremap <Leader>2 2gt
nnoremap <Leader>3 3gt
nnoremap <Leader>4 4gt
nnoremap <Leader>5 5gt
nnoremap <Leader>6 6gt
nnoremap <Leader>7 7gt
nnoremap <Leader>8 8gt
nnoremap <Leader>9 9gt

" --- C++ Highlighting (Optional for non-standard extensions) ---
autocmd BufNewFile,BufRead *.hxx set filetype=cpp

" --- CMake Highlighting ---
autocmd BufNewFile,BufRead CMakeLists.txt set filetype=cmake
autocmd BufNewFile,BufRead *.cmake set filetype=cmake

" --- Tmux Window Renaming ---

if exists('$TMUX')
    " 1. On entering a file, rename the tmux window to the filename
    autocmd BufEnter * if !empty(expand("%")) | call system('tmux rename-window "' . expand("%:t") . '"') | endif

    " 2. When quitting Vim, reset the window name to generic automatic naming (e.g., 'zsh', 'bash')
    autocmd VimLeave * call system('tmux set-window-option automatic-rename on')
endif
```

## .tmux.conf

```
unbind r
bind r source-file ~/.tmux.conf

# Pass truecolor through to programs like vim
set -as terminal-overrides ",*:Tc"

set -g prefix C-s

# act like vim
setw -g mode-keys vi

# Move to panes
bind-key Left select-pane -L
bind-key Down select-pane -D
bind-key Up select-pane -U
bind-key Right select-pane -R

# Switch windows (tabs) without needing the prefix key
bind-key -n S-Left previous-window
bind-key -n S-Right next-window

# Split panes
bind C-v split-window -v  # Prefix + Ctrl + v
bind C-s split-window -h  # Prefix + Ctrl + s

# List of plugins
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'christoomey/vim-tmux-navigator'
set -g @plugin 'dracula/tmux'

# -- Plugin Settings (Must be BEFORE the run command) --

set -g @dracula-show-powerline true
set -g @dracula-fixed-location "Toronto,ON"
set -g @dracula-plugins "weather"
set -g @dracula-show-fahrenheit false
set -g @dracula-show-flags true
set -g @dracula-show-left-icon session
set -g status-position bottom

set -g allow-rename on
set -g set-titles on
set -g set-titles-string '#S:#I:#W'

# -- Initialize TMUX plugin manager (Must be the VERY LAST line) --
run '~/.tmux/plugins/tpm/tpm'
```

## Key Bindings

### vim

| Key | Action |
|---|---|
| `Ctrl-n` | Toggle NERDTree file explorer |
| `Ctrl-p` | Fuzzy find files (fzf) |
| `\b` (Leader b) | Fuzzy find open buffers (fzf) |
| `\l` (Leader l) | Fuzzy search lines in current file (fzf) |
| `Tab` | Next tab |
| `Shift-Tab` | Previous tab |
| `Ctrl-t` | New tab, opened in current file's directory |
| `Ctrl-c` | Same as `Ctrl-t` — new tab in current file's directory |
| `\1` ... `\9` (Leader 1-9) | Jump directly to tab number 1-9 |
| `gt` / `gT` | Next / previous tab (vim built-in) |
| `{n}gt` | Jump to tab number `n` (vim built-in) |
| `Ctrl-f` / `Ctrl-b` | Page down / up (vim built-in) |
| `Ctrl-d` / `Ctrl-u` | Half page down / up (vim built-in) |

**NERDTree (when focused):**

| Key | Action |
|---|---|
| `Enter` / `o` | Open file / expand directory |
| `t` | Open file in a new tab |
| `i` / `s` | Open in horizontal / vertical split |
| `m` | Menu — create/delete/rename files |
| `R` | Refresh tree |
| `?` | Toggle help |

### tmux

Prefix key is `Ctrl-s` (not the default `Ctrl-b`).

| Key | Action |
|---|---|
| `Ctrl-s r` | Reload `~/.tmux.conf` |
| `Ctrl-s c` | New window |
| `Ctrl-s n` / `Ctrl-s p` | Next / previous window |
| `Ctrl-s {0-9}` | Jump to window by number |
| `Ctrl-s ,` | Rename current window |
| `Ctrl-s &` | Close current window |
| `Shift-Left` / `Shift-Right` | Next / previous window — no prefix needed |
| `Ctrl-s Left/Down/Up/Right` | Move between panes |
| `Ctrl-s Ctrl-v` | Split pane vertically |
| `Ctrl-s Ctrl-s` | Split pane horizontally |
| `Ctrl-s I` (capital I) | Install/update plugins via TPM |

### Shell (fzf, once `~/.fzf.bash` is sourced)

| Key | Action |
|---|---|
| `Ctrl-r` | Fuzzy search command history |
| `Ctrl-t` | Fuzzy find files, insert path at cursor |
| `Alt-c` | Fuzzy cd into a subdirectory |
